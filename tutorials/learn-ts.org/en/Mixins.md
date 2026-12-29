### Mixins

Tutorial
-------
Mixins are a design pattern that allows you to compose behaviors from multiple source objects into a new object. In TypeScript, this pattern can be achieved by combining multiple classes to form a new class. It's a way of reusing multiple class functionalities to form a new unique class.

Let's see a basic example:

    // Disposable Mixin
    class Disposable {
        isDisposed: boolean = false;
        dispose() {
            this.isDisposed = true;
        }
    }
    
    // Activatable Mixin
    class Activatable {
        isActive: boolean = false;
        activate() {
            this.isActive = true;
        }
        deactivate() {
            this.isActive = false;
        }
    }
    
    // The combined class
    class SmartObject implements Disposable, Activatable {
        constructor() {
            setInterval(() => console.log(`Active: ${this.isActive}, Disposed: ${this.isDisposed}`), 500);
        }
    
        interact() {
            this.activate();
        }
    
        // Disposable
        isDisposed: boolean = false;
        dispose: () => void;
    
        // Activatable
        isActive: boolean = false;
        activate: () => void;
        deactivate: () => void;
    }
    
    applyMixins(SmartObject, [Disposable, Activatable]);
    
    function applyMixins(derivedCtor: any, baseCtors: any[]) {
        baseCtors.forEach(baseCtor => {
            Object.getOwnPropertyNames(baseCtor.prototype).forEach(name => {
                derivedCtor.prototype[name] = baseCtor.prototype[name];
            });
        });
    }

In the example above, we have two classes `Disposable` and `Activatable` that act as our Mixins. We then use these to create a new class `SmartObject`.

Exercise
-------
Combine the `Logger` mixin with `Activatable` to create `LoggedActivatable`. Override both methods to log the messages shown below. Use `super.activate()` and `super.deactivate()` to keep the original state changes.

You can describe the added method with an interface named `LoggedActivatable` that extends `Logger`. TypeScript merges the interface with the class, while `applyMixins` copies the method at runtime.

Tutorial Code
-------
    class Activatable {
        isActive = false;

        activate() {
            this.isActive = true;
        }

        deactivate() {
            this.isActive = false;
        }
    }

    class Logger {
        log(message: string) {
            console.log(message);
        }
    }

    function applyMixins(derivedCtor: any, baseCtors: any[]) {
        baseCtors.forEach(baseCtor => {
            Object.getOwnPropertyNames(baseCtor.prototype).forEach(name => {
                if (name !== "constructor") {
                    derivedCtor.prototype[name] = baseCtor.prototype[name];
                }
            });
        });
    }

    // Define LoggedActivatable and apply the Logger mixin here.

    const item = new LoggedActivatable();
    item.activate();
    item.deactivate();

Expected Output
-------
    Activating...
    Deactivating...

Solution
-------
    class Activatable {
        isActive = false;

        activate() {
            this.isActive = true;
        }

        deactivate() {
            this.isActive = false;
        }
    }

    class Logger {
        log(message: string) {
            console.log(message);
        }
    }

    function applyMixins(derivedCtor: any, baseCtors: any[]) {
        baseCtors.forEach(baseCtor => {
            Object.getOwnPropertyNames(baseCtor.prototype).forEach(name => {
                if (name !== "constructor") {
                    derivedCtor.prototype[name] = baseCtor.prototype[name];
                }
            });
        });
    }

    interface LoggedActivatable extends Logger {}

    class LoggedActivatable extends Activatable {
        activate() {
            super.activate();
            this.log("Activating...");
        }

        deactivate() {
            super.deactivate();
            this.log("Deactivating...");
        }
    }

    applyMixins(LoggedActivatable, [Logger]);

    const item = new LoggedActivatable();
    item.activate();
    item.deactivate();
