# install (instalar)

Instalar la última versión

```winget install <aplicación>```

Instalar una versión específica

```winget install --id <ID aplicación> -v <versión>```

# list (enlistar)

Enlistar los programas instalados

```winget ls```

```winget list```

Enlistar los programas instalados con winget

```winget ls -s winget```

```winget list --source winget```

Enlistar los detalles de un programa especificado por la identificación

```winget ls --id <identificación>```

Enlistar los detalles de un programa especificado por el nombre

```winget ls --name <nombre>```

# search (buscar)

```winget search <nombre>```

# show (mostrar)

Mostrar las versiones de una aplicación

```winget show <ID aplicación> --versions```

# uninstall (desinstalar)

Desinstalar un programa por nombre

```winget rm --name <nombre>```

```winget remove --name <nombre>```

```winget uninstall --name <nombre>```

Desinstalar una versión específica

```winget uninstall --id <ID aplicación> -v <versión>```

# upgrade (subir versión)

```powershell
winget upgrade --id <ID aplicación>
```

# Referencias

- [Uso de la herramienta winget para instalar y administrar aplicaciones - Microsoft](https://learn.microsoft.com/es-mx/windows/package-manager/winget/)
- [Windows Package Manager Community Repository](https://github.com/microsoft/winget-pkgs)