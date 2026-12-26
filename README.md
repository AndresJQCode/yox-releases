# Yox

Cliente REST de escritorio para Windows. Guarda tus datos en tu equipo y funciona sin cuenta y sin conexión. Aquí sólo están las versiones para descargar; el código no es público.

**[Descargar la última versión](../../releases/latest)**

- `Yox-win-Setup.exe`: el instalador. Yox se actualiza cuando tú lo aceptas.
- `Yox-win-Portable.zip`: para usarlo sin instalar.
- Los demás archivos sirven para actualizar Yox y para [comprobar la descarga](#comprobar-la-descarga).

Necesitas Windows 11 de 64 bits.

## Windows avisa al abrir el instalador

El instalador todavía no lleva un certificado de Windows, así que SmartScreen puede mostrar «Windows protegió su PC». Descárgalo sólo de esta
página. Para seguir, elige «Más información» y luego «Ejecutar de todas formas». Algunas empresas lo bloquean y ahí no sale esa opción.

## Comprobar la descarga

Cada versión trae `Yox-X.Y.Z-SHA256SUMS`, con el SHA-256 de sus archivos. Calcula el del instalador y busca el mismo en esa lista:

```powershell
Get-FileHash .\Yox-win-Setup.exe
```

La lista va firmada. Para comprobar también que la hizo quien publica Yox, descarga su `.minisig` y la llave [`yox.key.pub`](yox.key.pub), y usa
[minisign](https://jedisct1.github.io/minisign/):

```powershell
minisign -V -p yox.key.pub -m Yox-X.Y.Z-SHA256SUMS
```

Debe decir que la firma es válida y, en «Trusted comment», el nombre de la lista con la versión que descargaste.

Las actualizaciones las comprueba Yox solo: rechaza las que no lleven esa firma.

## Licencias de terceros

Van con Yox, en la carpeta `licenses` junto a `yox.exe`. En Yox, ábrelas en «Ajustes → Acerca de → Licencias de terceros».

## Tus datos

Viven en `%APPDATA%\Yox`. Actualizar o desinstalar Yox no los borra.

La nube es opcional y por ahora sólo se entra con invitación. Si creas una cuenta, tú eliges qué organizaciones se sincronizan. Los valores de las
variables secretas se cifran en tu equipo y el servidor no los puede leer; lo demás, como nombres, URL y bodies, sí es legible en el servidor y para
Cloudflare, por donde pasa la conexión. Lo que eliminas de la nube puede seguir en los respaldos hasta 35 días.

---

**English.** Yox is a local-first desktop REST client for Windows 11 (64-bit). Get `Yox-win-Setup.exe` from the
[latest release](../../releases/latest). The installer has no Windows certificate yet, so SmartScreen may warn you: choose “More info”, then
“Run anyway”. The optional cloud is by invitation only for now: the values of secret variables are encrypted on your computer, but the
server, and Cloudflare in front of it, can read the rest, such as names, URLs and bodies. Backups may keep removed data for up to 35 days. To check a download, compare its SHA-256 with the signed `Yox-X.Y.Z-SHA256SUMS`. See [AVISO.md](AVISO.md) for the terms and the
third-party licenses.
