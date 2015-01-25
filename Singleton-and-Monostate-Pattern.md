There are two main approaches that can be taken to enforce the intent that a class must have only one instance. These two patterns are the Singleton and Monostate. This article will describe the costs and tradeoffs that come with implementing a class using these patterns.

##Singleton
Implementation:
```java
public class Singleton
{
  private static Singleton theInstance = null;
  private Singleton() {}

  public static Singleton Instance()
  {
    if (theInstance == null)
      theInstance = new Singleton();
    return theInstance;
  }
}
```
### Benefits
* **Cross Platform:** Using appropriate middleware, (e.g. RMI) Singleton can be extended to work across many JVMs and many computers.
* **Applicable to any class:** You can change any class into a singleton simply by making its constructors private and by adding the appropriate static functions and variable.
* **Can be created through derivation:** Given a class, you can create a subclass that is a singleton.
* **Lazy Evaluation:** If the singleton is never used, it is never created.

### Costs of the Singleton
* **Destruction is undefined:** There is no good way to destroy or decommission a singleton. If you add a decommision method that nulls out `theInstance`, other modules in the system may still be holding a reference to the singleton. Subsequent calls to `Instance` will cause another instance to be created, causing two concurrent instances to exist. This problem is particularly acute in C++ where the instance can be destroyed, leading to possible dereferencing of a destroyed object.
* **Not inherited:** A class derived from a singleton is not a singleton. If it needs to be a singleton, the static function and variable need to be added to it.
* **Efficiency:** Each call to `Instance` invokes the `if` statement. For most of those calls, the `if` statement is useless.
* **Non-transparent:** Users of a singleton know that they are using a singleton because they must invoke the `Instance` method.

### Singleton in Action
* Database access class.
  * Instead of scattering usage of third party API to access database all over code, use a singleton to enforce a single entry point into third party API.
  * Make is easy to put checks, counters and locks in `UserDatabaseSource` that enforce the access and structure conventions mentioned earlier.

UserDatabase Interface
```java
public interface UserDatabase
{
  User readUser(String userName);
  void writeUser(User user);
}
```

UserDatabaseSource Singleton
```java
public class UserDatabaseSource implements UserDatabase
{
  private static UserDatabase theInstance =new UserDatabaseSource();

  public static UserDatabase instance()
  {
    return theInstance;
  }

  private UserDAtabaseSource() {}

  public User readUser(String userName)
  {
    // Some Implementation
  }

  public void writeUser(User user)
  {
    // Some Implementation
  }
}
```

## Monostate
* The Monostate pattern is another way to achieve singularity. It works though a completely different mechanism.
* Has behavior of `Singleton` without imposing the constraint of a single instance.

```java
public class Monostate
{
  private static int itsX = 0;
  public Monostate() {}

  public void setX(int x)
  {
    itsX = x;
  }

  public int getX()
  {
    return itsX;
  }
}
```

### Benefits of Monostate
* **Transparency:** Users of a monostate do not behave differently than users of a regular object. The users do not need to know that the object is monostate.
* **Derivability:** Derivatives of a monostate are monostates. Indeed, all the derivatives of a monostate are part of the same monostate. They all share the same static variables.
* **Polymorphism:** Since the methods of a monostate are not static, they can be overridden in a derivative. Thus different derivatives can offer different behavior over the same set of static variables.
* **Well defined creation and destruction:** The variables of a monostate, being static, have well defined creation and destruction times.

### Costs of Monostate
* **No conversion:** A non monostate class cannot be converted into a monostate class through derivation.
* **Efficiency:** A monostate may go through many creations and destructions because it is a real object. The operations are often costly.
* **Presence:** The variables of a monostate take up space, even if the monostate is never used.
* **Platform local:** You can't make a monostate work across several JVM instances or across several platforms.

### Turnstyle Example
* Consider implementing the simple finite state machine for a subway turnstile.
  * Turnstile begins in the `Locked` state.
  * In the lock state
    * Coin is deposited
      * Transitions to Unlocked state.
      * Alarm turns off
      * Deposits coin into collection bin
    * Attempt to pass in this state will trigger alarm
  * In the unlock state:
    * Coin
      * Extra money will be refunded
    * Attempts to pass
      * Transition to lock state
      * Alarm turns on

```java
public class Turnstyle
{
  private static boolean isLocked = true;
  private static boolean isAlarming = false;
  private static int itsCoins = 0;
  private static int itsRefunds = 0;
  protected final static Turnstyle LOCKED = new Locked();
  protected final static Turnstyle UNLOCKED = new Unlocked();
  protected static Turnstyle itsState = LOCKED;
  public void reset()
  {
    lock(true);
    alarm(false);
    itsCoins = 0;
    itsRefunds = 0;
    itsState = LOCKED;
  }
  public boolean locked()
  {
    return isLocked;
  }
  public boolean alarm()
  {
    return isAlarming;
  }
  public void coin()
  {
    itsState.coin();
  }
  public void pass()
  {
    itsState.pass();
  }
  protected void lock(boolean shouldLock)
  {
    isLocked = shouldLock;
  }
  protected void alarm(boolean shouldAlarm)
  {
    isAlarming = shouldAlarm;
  }
  public int coins()
  {
    return itsCoins;
  }
  public int refunds()
  {
    return itsRefunds;
  }
  public void deposit()
  {
    itsCoins++;
  }
  public void refund()
  {
    itsRefunds++;
  }
}

class Locked extends Turnstyle
{
  public void coin()
  {
    itsState = UNLOCKED;
    lock(false);
    alarm(false);
    deposit();
  }
  public void pass()
  {
    alarm(true);
  }
}

class Unlocked extends Turnstyle
{
  public void coin()
  {
    refund();
  }
  public void pass()
  {
    lock(true);
    itsState = LOCKED;
  }
}
```

The following example shows some of the useful features of Monostate pattern. It takes the advantage of the ability for monostate derivatives to be polymorphic, and that monostate derivatives are themselves monostate. This example also shows how difficult it can be to turn a monostate into a non-monostate.

## Conclusion
* Singleton is best used when you have an existing class that you want to constrain through derivation, and you don't mind that everyone will have to call the `instance()` method to gain access.
* Monostate is best used when you want the singular nature of the class to be transparent to users, or when you want to employ polymorphic derivatives of the single object.

## References
* [http://www.objectmentor.com/resources/articles/SingletonAndMonostate.pdf](http://www.objectmentor.com/resources/articles/SingletonAndMonostate.pdf)
  * Derived from a chapter of The Principles, Patterns, and Practices of Agile Software Development, Robert C. Martin, Prentice Hall, 2002.