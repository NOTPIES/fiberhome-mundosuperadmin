# PoC superadmin FiberHome HG5853SF (Mundo Chile)

Este repositorio documenta un bypass probado en un FiberHome HG5853SF de Mundo. El resultado importante es que ya no dependemos de la clave genérica `admin/%0|F?H@f!berhO3e`, ni de hacer reset de fabrica, ni de desconectar la fibra.

## Resumen

El acceso completo/por admin/operaciones ya no existe normalmente porque TR-069 (introducido por Mundo hace algunas semanas) bloquea o reescribe esas credenciales. Segun esa explicacion, la unica forma de poder modificar configs seria:

1. Hacer reset de fabrica.
2. Desconectar la fibra.
3. Mantener presionado reset por X segundos.
4. Entrar con `admin/%0|F?H@f!berhO3e`.
5. Configurar lo necesario antes de volver a conectar o salir.

Eso es cierto para ese metodo antiguo, pero no para este PoC. Este PoC usa una falla distinta: con la cuenta basica `user/user1234`, el router permite leer nodos internos TR-069 desde la API web sin validar correctamente el nivel de usuario.

## Hallazgo

La API `get_value_by_xmlnode` no aplica control de permisos por nodo. Una sesion autenticada como usuario basico puede leer valores sensibles del modelo de datos, incluyendo la password superadmin web.

En el equipo probado, ese valor devolvio la clave superadmin real en plaintext, permitiendo acceder nuevamente a la cuenta superadmin.
Con esa credencial se entra al panel completo con nivel `0`, mostrando los menus:

```text
Status / Network / Security / Application / Management
```

## Que cambia

La clave `admin/%0|F?H@f!berhO3e` equivale al metodo de fabrica. Ese acceso se pierde cuando el equipo queda gestionado por el ISP mediante TR-069, porque el ACS puede cambiar, bloquear o sobrescribir configuraciones.

Este PoC no intenta usar esa clave antigua. Primero entra como `user/user1234`, luego lee directamente la clave superadmin actual guardada por el equipo. Por eso funciona aun cuando TR-069 ya cambio la password original.

## Papel de TR-069

TR-069 es el sistema de gestion remota del ISP. En este equipo esta apuntando al ACS de Mundo y tiene credenciales propias. El PoC tambien puede leer esos datos porque estan en el mismo modelo interno.

En la prueba se observaron datos como:

```text
ACS URL: http://10.100.20.82:8080/
ACS user: mundo
ACS pass: Pac1f1c0
```

TR-069 es relevante porque:

1. Puede imponer configuraciones del ISP.
2. Puede cambiar passwords administrativas.
3. Puede dejar campos bloqueados en la interfaz web.
4. Puede revertir cambios despues de reinicios o reprovisionamiento.

Pero TR-069 no impide este PoC, porque la vulnerabilidad esta en la API local del panel web.

## Uso del PoC JavaScript

Archivo principal:

```text
poc_auto.js
```

Uso recomendado:

1. Abrir `http://192.168.1.1/login.html`.
2. Crear un marcador/bookmarklet con el contenido de `poc_auto.js` como URL, o pegar el payload en la consola del navegador (devtools consola).
3. Ejecutarlo estando en la pagina del router.
4. Esperar unos segundos.

El PoC hace esto automaticamente:

1. Inicia sesion como `user/user1234` si todavia no estas dentro.
2. Lee la credencial superadmin actual desde `WebSuperPassword`.
3. Lee configuracion de SSH, FTP, Telnet y TR-069.
4. Cierra la sesion basica.
5. Inicia sesion como superadmin.
6. Verifica que el menu completo tenga `Security` y `Application`.

## Notas

SSH y FTP aparecen en la configuracion interna, pero en esta firmware no quedaron accesibles desde LAN durante las pruebas. Eso indica que las claves existen en el modelo TR-069, pero los daemons no necesariamente estan levantados o expuestos.

La modificacion directa de algunos campos TR-069, como `ManagementServer.URL` o `isTr069Modifiable`, devolvio `HTTP_BAD_REQUEST`. Esos campos estan protegidos para escritura desde la API web, aunque siguen siendo legibles por la falla (se puede desactivar el perfil WAN de tr069 ojo si).
