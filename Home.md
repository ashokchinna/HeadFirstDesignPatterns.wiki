Design Principle:-

1) Identify the aspects of your application that vary and separate them from what stays the same.

2) Program to an interface, not an implementation.

	“Program to an interface” really means “Program to a supertype.”
	
	The point is to exploit polymorphism by programming to a supertype so that the actual runtime object isn’t locked into the code.



