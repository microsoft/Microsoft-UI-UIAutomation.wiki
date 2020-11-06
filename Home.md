Remote operation abstraction wrapper introduction

Remote operation is designed to achieve multiple queries in classic UIA
concept to provider side by spending only one cross process call. This
document is written to share basic information and tips for the usage of
remote operation abstraction wrapper library. The remote operation
abstraction library is designed to helper programmers to more easily
adopt remote operation code in the C++ project that contains a lot of
usage of classis UIA APIs.

1.  Necessary and basic concept in remote operation abstraction

-   **Local objects VS Remote objects**

Local object means the object is already in local context, which means
the client could immediately resolve it to corresponding local types.
For example, a *UiaBool* could be resolved to a local *bool* type in
C++, one *UiaElement* could be resolve to a
*wil::com_ptr\<IUIAutomationElement\>* by using different operator
overload implementation in the abstraction wrapper. Remote object means
this object is a stand-in object that represents a one object inside the
remote operation, until the remote operation finishes and the object is
done being evaluated, this object could not yet be resolved to local
types to be further used. Attempting to use a remote object as local
object will result in an exception raised, which is a common error when
first started using remote operation.

-   **Remote operation builder step and execution step**

Both of these two steps are part of program runtime, the builder steps
here means, we prepare the remote operation including to create
stand-ins objects and remote operation instructions. In a very short
way, it is the time before Resolve is being called. After Resolve is
called, remote operation builds up a graph and serialize bytecode
sending across the pipe to execute it, which is the execution step.

-   **Scope**

Remote operations will only start to execute on the outer most context.
What this means is that Often time we will see/use code like below, from
the piece of code below alone, we are not able to say if the remote
operation will start to operate or not, or more importantly here,
whether the *supportsTextSelection* variable will be resolved to local
object not.

   ```
       auto operationScope = UiaOperationScope::StartOrContinue();

    UiaTextRange caretRangeWrapped(caretRange);

    UiaBool supportsTextSelection = IsTextSelectionSupported();

    operationScope.BindResult(supportsTextSelection);

    operationScope.Resolve();
  ```


If there is no UiaOperationScope started before this piece of the code,
then this code will be executed immediately once *Resolve()* is called
and the *supportsTextSelection* result will be resolved to local, then
the following code could just use it. But if this code is implemented in
a helper function which is called by another function in which started
an operation scope already, then this piece won't actually be executed
when this *Resolve* is called, instead it will only start to execute
when the last/outer most *Resolve* is called. Also, the
*supportsTextSelection* UiaBool will remain at remote object so that
further/unfinished remote operation could continue to use it.

2.  Tips for using remote operation abstraction wrappers

One Common concept that is very easy to be confused during coding is
that if one certain object represents a local object or a remote object.
The following two tips are about this.

-   **Always use *BindInput* for the function input parameters**.

When the input types are high level abstraction types, it could be
either be local object or remote object during the runtime depending on
the caller of function running in remote scope or not. To guarantee for
the remote operation defined in this function could execute without
problem, it is good practice to *BindInput* for input parameters.

-   **Object created inside the remote scope will become remote object
    automatically based on the wrapper implementation.**

No need to BindInput, but it does not hurt.

-   **When to use 'If' from wrapper operation scope and when to use 'if'
    provided from native C++?**

Generally if the object is available at the builder stage of the remote
operation, then we could just use the C++ if but if the variable is
available only during the remote operation runtime stage, meaning
evaluating/running on the provider side, then we must use *If* from
operation scope. Example from the piece of the code in previous section,
the *supportsTextSelection* is only available when remote operation
being run, you can see this from the it is actually a variable created
inside remote operation, we don't it is *true* or *false* before the
remote operation started.

-   **StartNew, StartOrContinue, or ContinueIfRemote?**

StartNew and StartOrContinue will both guarantee the code in the scope
to be run in remote operation. Normally we tend to use StartOrContinue
first because it will seamlessly work regardless of the caller running
with remote operation or not. But there could be cases that we prefer or
have to use StartNew, the principle we are following is that if this
remote operation could or should never run inside another remote
operation then we use StartNew. One practical case is that some variable
could be used to update the class member, so we cannot afford to wait it
to be deferred evaluated due to existing outer context, it has to be
evaluated within the current context. ContinueIfRemote is used normally
when the current scope does not involve cross process call, but the
caller of this function could be both local and remote cases. When the
caller of this function operates in the remote operation, then we have
to create remote object in this case, so the scope will become remote
context in this case. But if the call is operate in local context, then
everything remains local.

-   **Exceptions in lambda**

We **cannot** throw exception on purpose in lambda expressions. It is
normal if the code calling API returns failure, but we should not write
code to throw exception by ourself inside a lambda expression, because
this code will be executed.

Here is an example about what this really means,
```
    UiaInt i{ 0 };

    operationScope.If(i == UiaInt(1), \[&\]()

    {

        THROW_HR(E_UNEXPECTED);

    });
```
The logic appeared to be harmless at the first glance, but this lambda
will **always** execute at the remote operation builder step. So remote
operation will actually abort due to this exception. This is also a
common pitfall when we refactor Narrator code trying to throw failure
when unexpected.``
