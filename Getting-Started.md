Después de instalar NetBillX y tener configurado tu MikroTik para Hotspot:

1. Ve a **Settings** y ajusta las configuraciones necesarias según tu operación.
2. Ve a **Network -> Routers** y agrega tu MikroTik.  
   Si utilizas Radius, ve a **Network -> Radius NAS** y agrega tu MikroTik.
3. Ve a **IP Pool** y crea los Pools de IP necesarios (para Pool de Expirados o Pool PPPOE; Hotspot no utiliza Pool).
4. Ve a **Services -> Bandwidth Plans** y crea nuevos planes de ancho de banda para tus clientes.
5. Ve a **Services -> Hotspot Plans** y crea nuevos planes para clientes Hotspot.
6. Ve a **Services -> PPPOE Plans** y crea nuevos planes para clientes PPPOE.
7. Ve a **Services -> Balance Plans** y crea planes de saldo para clientes.
8. Ve a **Prepaid -> Prepaid Vouchers** y comienza a generar vouchers.
9. Inicia la comercialización de servicios Hotspot.

Para PPPOE, puedes definir una contraseña fija para el usuario modificando el campo **PPPOE Password** en el perfil del cliente.  
Cuando el cliente cambie su contraseña desde el sistema, esto no modificará la contraseña PPPOE configurada.