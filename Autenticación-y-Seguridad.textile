Proveedor de identidad: Keycloak
Flujo: Client Credentials (JWT)
Obtener token:
POST https://cdccli.correoargentino.com.ar/auth/realms/{realm}/protocol/openid-connect/token
Datos requeridos:
Client ID
Client Secret
Nota: La solución incluye el uso de refresh tokens.
Pendiente: Definir tiempos de vida de access_token y refresh_token.