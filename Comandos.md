## Ayuda

```powershell
Get-Help
```

## Obtener información del anfitrión
Incluye la versión de PowerShell

```powershell
Get-Host
```

## Políticas de Ejecución

### Obtener la política de ejecución actual

```powershell
Get-ExecutionPolicy
```

### Obtener la política de ejecución de proceso

```powershell
Get-ExecutionPolicy -Scope Process
```

### Configurar la política de ejecución

Omitir la política de ejecución de guiones locales para la terminal actual.

```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
```


Ejecución de guiones locales sin verificación para la terminal actual.

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
```

## Obtener la ruta a un programa

```powershell
Get-Command <programa>
```

## Personalización de la Terminal

### Set-PSReadLineOption [^1]
Personaliza el comportamiento de la edición de línea de comandos en PSReadLine.

```powershell
Set-PSReadLineOption
```

## Split-Path [^2]
Devuelve la parte especificada de una ruta de acceso.

```powershell
Split-Path -Path <ruta>
```

## Probar conexiones TCP

```powershell
Test-NetConnection -ComputerName <DNS o IP> -Port <número de puerto>
```

## Usuario

### Obtener el usuario actual

```cmd
whoami
```

### Obtener los grupos del usuario actual
```cmd
whoami /groups
```

## Referencias

- [Sistema de ayuda - Microsoft Learn](https://learn.microsoft.com/es-mx/powershell/scripting/learn/ps101/02-help-system)
- [Comandos de Windows - Microsoft Learn](https://learn.microsoft.com/es-mx/windows-server/administration/windows-commands/windows-commands)

[^1]: [Set-PSReadLineOption](https://learn.microsoft.com/es-mx/powershell/module/psreadline/set-psreadlineoption)
[^2]: [Split-Path](https://learn.microsoft.com/es-mx/powershell/module/microsoft.powershell.management/split-path)