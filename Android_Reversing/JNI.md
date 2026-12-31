JNI stands for Java Native Interface.
Its used for performance optimisations and essentially uses C code in the background and attaches itself to android java.
Understanding these functions becomes important as these functions often are more closer to the operating system and can be explioted to access the application at a much more granular level and to bypass java/kotlin controls.
These functions can be hooked onto by dynamic analysis tools like frida, where a script can be attached to it.

It is used in large numbers, and gives an insight on which parts of the program are more natively applied than the rest, which helps narrow down the structure of the program more. This part also needs to be updated more regularly, as the severity of vulnerabilities here can be more in weight than many other parts.
Jadx is a good tool to view reversed code from dex files, and helps in getting an understanding of the programming logic used in the code.

Example JNI code:

```
public class HelloJNI {  // Save as HelloJNI.java
   static {
      System.loadLibrary("hello"); // Load native library hello.dll (Windows) or libhello.so (Unixes)
                                   //  at runtime
                                   // This library contains a native method called sayHello()
   }
 
   // Declare an instance native method sayHello() which receives no parameter and returns void
   private native void sayHello();
 
   // Test Driver
   public static void main(String[] args) {
      new HelloJNI().sayHello();  // Create an instance and invoke the native method
   }
}
```

referenced site for code: https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html (NTU Singapore)


