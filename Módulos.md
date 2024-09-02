## Find (encontrar)

```powershell
Find-Module -Name <nombre del módulo>
```

## Import (importar)

```powershell
Import-Module <ruta\nombre del módulo.psm1>
```

Al desarrollar, para incorporar los cambios realizados se debe forzar la
importación.

```powershell
Import-Module -Name <ruta\nombre del módulo.psm1> -Force
```

## Install (instalar)

Instalar una version específica para el usuario actual.

```powershell
Install-Module -Name <nombre del módulo> -RequiredVersion <versión> -Scope CurrentUser
```

## New (nuevo)

### Manifiesto

```powershell
New-ModuleManifest
```

## Remove (remover)

Remover un módulo que ha sido previamente cargado en la memoria.

```powershell
Remove-Module -Name <nombre del módulo>
```

## Referencias
* [Instalación de un módulo PowerShell - Microsoft](https://learn.microsoft.com/es-mx/powershell/scripting/developer/module/installing-a-powershell-module)
* [Módulos de script - Capítulo 10 - Microsoft Learn](https://learn.microsoft.com/es-mx/powershell/scripting/learn/ps101/10-script-modules)