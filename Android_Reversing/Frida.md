Frida is a dynamic instrumentation toolkit. It puts code inside live processes and operating system kernels, where a function can be hooked, one can trace private code, and change behavior while the target keeps running.

Frida can be sent as an injection, with help of a frida server. Custom payload can be sent to app while it is running and towards a specific function in it during runtime.

It uses a dedicated script, which is mostly written in javascript.
Reference for javascript API: https://frida.re/docs/javascript-api/

for android frida setup: https://frida.re/docs/android/

example script:

```
const commonCrypto = Process.getModuleByName('libcommonCrypto.dylib');
const f = commonCrypto.getExportByName('CCCryptorCreate');
Interceptor.attach(f, {
  onEnter(args) {
    console.log('CCCryptorCreate called from:\n' +
        Thread.backtrace(this.context, Backtracer.ACCURATE)
        .map(DebugSymbol.fromAddress).join('\n') + '\n');
  }
});
```
