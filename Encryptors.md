 

## `EncryptorService`

El `EncryptorService` es una clase que proporciona servicios de encriptación y desencriptación de datos. Implementa la interfaz `IEncryptorService` y utiliza opciones de configuración definidas en `EncryptorOption`.

### Métodos

- **`Encrypt(string plainText)`**:  
  Encripta un texto plano y devuelve el texto encriptado.

  **Parámetros**:
  - `plainText` (string): El texto que se desea encriptar.

  **Retorno**:
  - `string`: El texto encriptado.

  **Uso**:
  ```csharp
  var encryptedText = encryptorService.Encrypt("Texto a encriptar");
  ```

- **`Decrypt(string cipherText)`**:  
  Desencripta un texto encriptado y devuelve el texto original.

  **Parámetros**:
  - `cipherText` (string): El texto encriptado que se desea desencriptar.

  **Retorno**:
  - `string`: El texto desencriptado.

  **Uso**:
  ```csharp
  var decryptedText = encryptorService.Decrypt("Texto encriptado");
  ```

## `FoundationKitAesEncryptorMiddleware`

El `FoundationKitAesEncryptorMiddleware` es un middleware que intercepta las solicitudes HTTP entrantes y aplica encriptación o desencriptación según sea necesario. Utiliza el servicio `IEncryptorService` para realizar estas operaciones.

### Uso

Este middleware se configura en la tubería de middleware de la aplicación para procesar las solicitudes entrantes antes de que lleguen a los controladores.

**Ejemplo de configuración en `Program.cs`**:
```csharp
var app = builder.Build();

app.UseMiddleware<FoundationKitAesEncryptorMiddleware>();

app.UseAuthorization();

app.MapControllers();

app.Run();
```

## Configuración en `Program.cs`

En el archivo `Program.cs`, se configura la aplicación para utilizar los servicios y middleware proporcionados por FoundationKit.

### Pasos de Configuración

1. **Agregar Servicios de FoundationKit**:  
   Se añaden los servicios necesarios al contenedor de dependencias.

   ```csharp
   builder.Services.AddFoundationKitIdentityWithMapper<User, ApplicationIdentityDbContext>(Assembly.GetExecutingAssembly());
   builder.Services.AddFoundationKitAesEncryptor(builder.Configuration);
   ```

2. **Configurar Middleware**:  
   Se añade el middleware de encriptación a la tubería de procesamiento de solicitudes.

   ```csharp
   var app = builder.Build();

   app.UseMiddleware<FoundationKitAesEncryptorMiddleware>();

   app.UseAuthorization();

   app.MapControllers();

   app.Run();
   ```

### Consideraciones

- **Orden del Middleware**:  
  Es importante que el `FoundationKitAesEncryptorMiddleware` se añada antes de cualquier middleware que procese las solicitudes, para asegurar que la encriptación y desencriptación se manejen correctamente.

- **Configuración de Opciones**:  
  Asegúrese de que las opciones de encriptación (`EncryptorOption`) estén correctamente configuradas en el archivo de configuración de la aplicación (`appsettings.json` o equivalente).

---

#Generar key
```cs
using System;
using System.Security.Cryptography;

class Program
{
    static void Main()
    {
        using (var rsa = RSA.Create(2048)) // Puedes usar 2048 o 4096 bits
        {
            var privateKey = Convert.ToBase64String(rsa.ExportRSAPrivateKey());
            var publicKey = Convert.ToBase64String(rsa.ExportRSAPublicKey());

            Console.WriteLine("Private Key (base64):");
            Console.WriteLine(privateKey);

            Console.WriteLine("\nPublic Key (base64):");
            Console.WriteLine(publicKey);
        }
    }
}

```

Esta documentación proporciona una visión general de los componentes clave relacionados con la encriptación en el proyecto y cómo configurarlos en la aplicación.

