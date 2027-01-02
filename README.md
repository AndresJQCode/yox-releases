# Yox

Cliente REST de escritorio para Windows y Mac. Guarda tus datos en tu equipo y funciona sin cuenta y sin conexión. Aquí sólo están las versiones para descargar; el código no es público.

**[Descargar la última versión, para Windows o Mac](../../releases/latest)**

Para Windows:

- `Yox-win-Setup.exe`: el instalador. Yox se actualiza cuando tú lo aceptas.
- `Yox-win-Portable.zip`: para usarlo sin instalar.
- Los demás archivos sirven para actualizar Yox y para [comprobar la descarga](#comprobar-la-descarga).

Necesitas Windows 11 de 64 bits.

Para Mac, `Yox-X.Y.Z-mac-arm64.dmg`: ábrelo y arrastra Yox a Aplicaciones. Necesitas un Mac con Apple Silicon y macOS 12 o posterior. Desde la 0.5.0, Yox
se actualiza cuando tú lo aceptas, si está en Aplicaciones. Si tienes una versión anterior, descarga el `.dmg` una vez más.

## Windows avisa al abrir el instalador

El instalador todavía no lleva un certificado de Windows, así que SmartScreen puede mostrar «Windows protegió su PC». Descárgalo sólo de esta
página. Para seguir, elige «Más información» y luego «Ejecutar de todas formas». Algunas empresas lo bloquean y ahí no sale esa opción.

## macOS bloquea Yox la primera vez

Yox todavía no lleva la firma de Apple. Descárgalo sólo de esta página, ábrelo una vez y ve a Ajustes del Sistema → Privacidad y seguridad → «Abrir
igualmente». Algunas empresas lo bloquean y ahí no sale esa opción. Si macOS pregunta por la clave de Yox en el llavero, elige «Permitir siempre»: con ella se
cifran tus secretos.

## Comprobar la descarga

Desde la 0.3.0, cada versión trae dos listas con el SHA-256 de sus archivos: `Yox-X.Y.Z-SHA256SUMS`, la de Windows, y `Yox-X.Y.Z-mac-SHA256SUMS`, la de Mac.

En Windows, calcula el del instalador y busca el mismo en la lista:

```powershell
Get-FileHash .\Yox-win-Setup.exe
```

En Mac, deja la lista y el `.dmg` en una carpeta y corre ahí:

```bash
shasum -a 256 --ignore-missing -c Yox-X.Y.Z-mac-SHA256SUMS
```

Las dos listas van firmadas. Para comprobar también que las hizo quien publica Yox, descarga el `.minisig` de la tuya y la llave
[`yox.key.pub`](yox.key.pub), y usa [minisign](https://jedisct1.github.io/minisign/). Para la de Windows:

```powershell
minisign -V -p yox.key.pub -m Yox-X.Y.Z-SHA256SUMS
```

Para la de Mac:

```bash
minisign -V -p yox.key.pub -m Yox-X.Y.Z-mac-SHA256SUMS
```

Debe decir que la firma es válida y, en «Trusted comment», el nombre de la lista con la versión que descargaste.

Las actualizaciones las comprueba Yox solo: rechaza las que no lleven esa firma.

## Licencias de terceros

Van con Yox, en la carpeta `licenses`: junto a `yox.exe` o, en Mac, en `Yox.app/Contents/Resources`. En Yox, ábrelas en «Ajustes → Acerca de → Licencias de terceros».

## Tus datos

Viven en `%APPDATA%\Yox` o, en Mac, en `~/Library/Application Support/Yox`. Actualizar o desinstalar Yox no los borra.

La nube es opcional y por ahora sólo se entra con invitación. Si creas una cuenta, tú eliges qué organizaciones se sincronizan. Los valores de las
variables secretas se cifran en tu equipo y el servidor no los puede leer; lo demás, como nombres, URL y bodies, sí es legible en el servidor y para
Cloudflare, por donde pasa la conexión. Lo que eliminas de la nube puede seguir en los respaldos hasta 35 días.

---

**English.** Yox is a local-first desktop REST client for Windows 11 (64-bit) and Mac. On Windows, get `Yox-win-Setup.exe` from the
[latest release](../../releases/latest). The installer has no Windows certificate yet, so SmartScreen may warn you: choose “More info”, then
“Run anyway”. For a Mac with Apple Silicon (macOS 12 or later), get the `.dmg` from the same release and drag Yox to
Applications; it is not signed by Apple yet, so open it once and then choose “Open Anyway” in System Settings → Privacy & Security. Yox updates itself when you
accept, on Mac from 0.5.0 on and only from Applications; if your Mac has an earlier version, download the `.dmg` once more. The optional cloud is by invitation only for now: the values of secret variables are encrypted on your computer, but the
server, and Cloudflare in front of it, can read the rest, such as names, URLs and bodies. Backups may keep removed data for up to 35 days. To check a download, compare its SHA-256 with the signed list: `Yox-X.Y.Z-SHA256SUMS` on Windows or `Yox-X.Y.Z-mac-SHA256SUMS` on Mac. See [AVISO.md](AVISO.md) for the terms and the
third-party licenses.
