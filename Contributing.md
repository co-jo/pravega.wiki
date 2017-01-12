All contributions need to be submitted via github pull requests, and they must adhere to the guidelines described below. It is at the discretion of the committer merging the code to determine whether any of the guidelines described below can be violated exceptionally.

# Pull Requests
All submissions to the master are done through pull requests. If you'd like to make a change:

1. [[Create an issue|https://github.com/emccode/pravega/issues/new]] describing the problem / feature.
1. Fork a branch.
1. Make your change.
1. Verify all tests are passing and checkstyle is happy.
1. Submit a pull request.

# Voting on a pull request
Committers are the folks with write access to the repository. Only committers are able to merge code into the master branch. 

All community members can vote, but only committers have binding votes to code changes. To accept a set of changes, we use a lazy approval process. For any given code change, it is sufficient to have a +1 binding vote. In the case there is a -1 binding vote, the process switches to lazy consensus: _minimum of three votes and all of them must be +1 votes._ Clearly, the previous -1 needs to be reverted.

After the first vote, we should give at least 24 hours for other committers to cast their votes before merging.

The possible votes are:

* +1, yes I want these changes in
* +0, I'm not entirely convinced, but looks ok
* -0, I'm not entirely convinced, and it could be problematic
* -1, These changes do not look good because...

Note that 0+ and 0- are advisory and they do not really count. This should be rarely used, but it is available when folks want to express an opinion without actually giving a counting vote.

# Merging a pull request
After review and voting, a pull request should be merged. 
* The person performing the merge should different from the person submitting the pull request.
* Changes should be squashed when merging to keep the history concise.

# Lombok
Pravega uses [[lombok|https://projectlombok.org/]] to reduce boiler plate code. If you use an IDE you'll need to install a plugin to make the IDE understand it. See [[their instruction|https://projectlombok.org/download.html]] on how to do that.

# Code Style
The base for these is [Oracle Code Conventions](http://www.oracle.com/technetwork/java/codeconvtoc-136057.html) - a pretty verbose document, if you have time to read it.

## Checkstyle-enforced rules
Please refer to [our checkstyle rules](https://github.com/emccode/pravega/blob/master/checkstyle/checkstyle.xml) for all enabled checkstyle rules. The same folder has code style files that can be imported in IntelliJ and Eclipse. Use them.

## Rules not enforceable by checkstyle
- **Comments**
    - Every comment starts with a space, followed by a capital letter (just like a real sentence). Except commented out code.
    - Every comment ends with a period (it's a sentence).
    - Empty line required before a line of comment (except if precended by another comment line or the first line in a code block)
    - No 'author' JavaDoc tags.
- **Code format** 
    - Empty line after the closing brace of each code block.
    - If a line needs to wrap around, place each parameter on its own line (i.e., if we have 3 params on a line, then 1, then 2, it looks really ugly)
    - Order class components like this:
        - Class variable declarations
        - Constructor
        - Auto-closeable implementation (if applicable)
        - Public methods (includes any interface implementations)
        - Package-private methods
        - Protected methods
        - Private methods
        - Static methods (public first, followed by private)
        - Nested classes, interfaces, enums
- **Annotations**
    - Use the @Override attribute to mark every method that is implemented from an interface or overridden from a super class.
	- All guarded fields should be annotated by '@GuardedBy'.
	- Use Lombok for equals()/hash() if possible.
- **Class organization**
    - No public nested classes. The only exception is data-only classes (no logic). 
        - For example, if class Foo has class Bar that only has get() methods, this is OK. But if Bar has other complex logic baked in it, then Bar needs to be its top level class. 
        - Public nested interfaces or enums are OK, as long as they are mainly used inside the hosting class (in method signatures) and not used extensively outside of the class.
    - Every class, constructor, method should have the minimum possible visibility. If only private is needed, then make it private. Otherwise package-private, protected, public.
        - If a method needs to be made visible for testing, use the '@VisibleForTesting' tag.
    - Every public method should do its best to validate arguments, by means of using Preconditions (guava) or Exceptions (our extensions to Preconditions)
    - No singletons. Static constructors or factories are preferred.
    - No static non-final member variables.
- **Code organization**
    - Imports at the top of the file should be ordered alphabetically followed by all of the static imports ordered alphabetically.
    - Use "assert" to validate state when needed (after complex internal computations or at the beginning of private methods)
    - Don't hide a member variable with a parameter name or local variable name. Exception: constructor arguments.
    - All members should be final if possible.
	- No code labels.
	- Methods whose name starts with 'get' should not block the current thread. Return a Future if you need to do async work.

## Desired checkstyle rules (not yet enforced, but soon will be)
- Check indentation (currently disabled because checkstyle does not like lambda expressions).
    - No tabs and 4-space indentation.
- Annotations should go on their own line above the thing they are annotating (AnnotationLocation with default values)
- Max line length (120).
- Javadoc
    - Enforce Javadoc on every public method of every protected/public class (currently disabled because there's lots of places where this is missing).
- No fallthrough in switch statement. (IE: each case should end with break;)
- No newlines between the keyword 'new' and name of the class being instantiated.

# Threading
All top level and non-private classes should be thread safe.

This is accomplished as follows:
* If a class can be made immutable; it should be. 
    * This is the easiest way to ensure thread safety.
* If a class has members that change; they should be protected by a lock.
    * When this lock is held, calls to 'external' objects that are not 'wholly owned' by the class with the lock should not be performed. This generally implies, but does not strictly require that blocking operations not be performed while a lock is held. 
    * If a blocking operation is performed under lock, it should be very obvious and clear that it is absolutely necessary.
* Prefer [Lombok's synchronized](https://projectlombok.org/features/Synchronized.html) to the Java synchronized keyword.
* When a member is protected by a lock it should be annotated with [@GuardedBy](https://github.com/misberner/jsr-305/blob/master/ri/src/main/java/javax/annotation/concurrent/GuardedBy.java) and the name of the lock object.
* Classes passed into or returned from methods should not be used to circumvent ownership, lock ordering etc. IE: Passing a mutable map to a setter is not ok, even if the map itself is threadsafe as the caller could retain a copy of it and modify it later to the surprise of the class holding it.
    * This is generally not a problem for "top level" classes being "wired together", but other mutable class being passed into or returned from a method should be viewed with suspicion, and avoided if possible. 

Within the Pravega host there are some more specific rules:
* Multiple operations can occur in parallel to each of the components of the system, even involving the same stream.
* All modifications to stream data should have a strictly defined order. 
    * Updates to the state for a stream should be atomic and involve no IO.
    * Each read should see data from one version. (IE: If events 1, 2, 3 are written it is unacceptable for 1 and 3 to be visible but not 2)
* All IO proceeds in parallel and is performed by dedicated pools.
* Callbacks should not perform blocking operations. They may update in-memory objects and queue blocking operations to be done later.


# Logging

To be consistent on what log levels mean what, use the following as a rough guide:

* Errors - Something bad happened that can't be automatically be handled, e.g., "There is no configured endpoint to connect to", "Data from X is corrupted".
* Warnings - Something bad has happened that can be handled, but you still might want to alarm on if there is a ton of them, e.g., "A connection has dropped".
* Info - Anything that would be required to be known by someone looking at a log to understand the state of the server in order to make sense of a strange error that happened subsequently. Note that this should not be frequent or very detailed that it imposes a significant performance penalty, e.g., "Connecting to host X."
* Debug - Information that is useful for debugging, it could be frequent and detailed. Keep in mind that occasionally we will want to run in production with debug on, so there should be some effort to minimize the impact to performance. E.g., "Event published successfully"
* Trace - Anything too detailed or frequent to be Debug. We do not expect production systems to run with trace level enabled.

Full stack traces should be logged at Error levels, but never at info levels or below. They should be logged at Warn level only if it is likely to have anything interesting. (e.g., A connection drop would not).

# Exceptions
* Runtime exceptions should be used in cases where the caller cannot reasonably be expected to do anything about it. `IllegalArgmentException` and `IllegalStateException` are good examples of what should be RuntimeExceptions
* Checked Exceptions should be used in cases where the caller will almost certainly be handling the exception. An example of this would be an exception on an RPC.
* In the **very specific case** where an exception defined and thrown in code that we have no ability to control, and is checked but that should have been defined as a RuntimeException, Lombok's @SneakyThrows can be used to correct this.
* Don't catch Error. This is a broad class of exceptions that we cannot be expected to recover from.
* When catching multiple exceptions that are handled with the same logic, the Java 8 multi-catch is preferred to using a parent class like "Exception" or "Throwable".
* Make sure caught exceptions are logged using a logger. (See logging above) But the same exception should not be logged repeatedly, i.e., don't catch log and then rethrow an exception.

A general guide to exception handling is [here](http://www.onjava.com/pub/a/onjava/2003/11/19/exceptions.html).

# Test cases
By default, all pull requests should include at least one test case. If it is a bug fix, then the test case should reproduce the issue it is fixing. If it is a new feature, then the test case(s) should cover all the new code and changes. Reviewers are expected to enforce this and request test cases from the contributor accordingly.

In some instances, providing a test case is really hard if not impossible, so it is acceptable for some pull requests to not have a test case, e.g., for some nasty race condition that is really hard to reproduce. In some cases, when doing the test is difficult but doable, we expect the contributor to go that extra mile and possibly build some classes that help with future test cases.

# TODOs in the code
We don't like TODOs in the code. It is really best if you sort out all issues you can see with the changes before we check the changes in. However, if you exceptionally need to leave a TODO comment in the code, we ask you to:

1. Create an issue explaining the remaining work that needs to be done
1. Reference the issue number in the comment

E.g., // TODO: Writing to /dev/null sounds like a bad idea (Issue #666)  

# Dependencies
Our code makes extensive use of:
* [Lombok](https://projectlombok.org/)
* [Guava](https://github.com/google/guava)
* [Commons-lang](https://commons.apache.org/proper/commons-lang/)

These libraries should be used whenever possible rather than adding more dependencies. Additionally feel free to make use of annotations in [JSR-305](https://mvnrepository.com/artifact/com.google.code.findbugs/jsr305). However additional dependencies need to be weighed carefully. If possible create a reusable class and place it in Common rather than adding an additional external dependency.

If an additional dependency is needed it should be scoped using a gradle target as narrowly as possible, so that other code does not accidently depend on it.