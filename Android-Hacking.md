# Use

https://mobile-security.gitbook.io/mobile-security-testing-guide/android-testing-guide/0x05b-basic-security_testing

# Configuration

## Configuramos los host con:


https://mobile-security.gitbook.io/mobile-security-testing-guide/android-testing-guide/0x05b-basic-security_testing#recommended-tools-host-computer

https://mobile-security.gitbook.io/mobile-security-testing-guide/ios-testing-guide/0x06b-basic-security-testing#basic-testing-operations

## Configuramos los clientes:


Metemos todas las apk con adb install
Metemos frida server (IMPORTANTE LA ARQUITECTURA)

`adb push frida-server-14.1.3-android-x86_64-1 /data/local/tmp/frida-server`
`adb shell "chmod 755 /data/local/tmp/frida-server"`
`adb root`
`adb shell`
`/data/local/tmp/frida-server &`


### Para rootear

Meterme ene la carpeta ~/Library/Android/sdk/emulator

Desde ahi ejecutar

```
./emulator -avd Pixel_2_XL_API_28 -writable-system
```

despues seguir con 

https://github.com/0xFireball/root_avd

### Meter certificado Burp


### Configuracion para interceptar trafico




TODO

### Herramientas

#### MobSF

```
docker run -it -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest
```

#### House

```
python3 app.py 7777
```


# STEPS


Check with drozer the attack surface

https://labs.f-secure.com/assets/BlogFiles/mwri-drozer-user-guide-2015-03-23.pdf


MobSF analisis




House



