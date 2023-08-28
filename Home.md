# FoundationKit

![icon](https://github.com/Orbis25/FoundationKit/assets/38229144/5a4060d0-55f7-4145-995b-7b5b3e90521e)

The fundamental kit of your application, which offers key components such as repositories, validations, base models, and configurations.

This library is separated in 4 components or nuggets:

- `FoundationKit` - Contains all implementations from the library.
- `FoundationKit.EntityFrameworkCore` - Contains the base DbContext and base models, configurations and access configuration for database.
- `FoundationKit.Repository` - Contains the base repositories.
- `FoundationKit.Extensions` - Contains the extensions for the library.


[![Release to NuGet](https://github.com/Orbis25/FoundationKit/actions/workflows/release.yml/badge.svg)](https://github.com/Orbis25/FoundationKit/actions/workflows/release.yml)

## [Roadmap]

`Only mark items are completed`

- [Getting Started](https://github.com/Orbis25/FoundationKit/wiki/Project-Initialization)
- [Repositories](https://github.com/Orbis25/FoundationKit/wiki/Repositories)
  - [Repository Pattern](https://github.com/Orbis25/FoundationKit/wiki/Repositories#baserepository) ✅
  - [Repository Pattern with AutoMapper](https://github.com/Orbis25/FoundationKit/wiki/Repositories#maprepository) ✅
  - Filter repository
  - Firebase Repository
- AMQP RABBIT Integration
- Services
  - NationalityService
  - StateService
  - CountryService
- Validation
  - DPI
  - DNI
  - CreditCard
  - cvv validation
  - Date validation
  - Get credit card type
- Configuration, models and enums
  - [BaseModels](https://github.com/Orbis25/FoundationKit/wiki/Base-Models#base-models) ✅
    - [BaseModel](https://github.com/Orbis25/FoundationKit/wiki/Base-Models#basemodel-class) ✅
    - [BaseBasicModel ](https://github.com/Orbis25/FoundationKit/wiki/Base-Models#basebasicmodel-class) ✅
    - [BaseOutput](https://github.com/Orbis25/FoundationKit/wiki/Base-Models#baseoutput-class) ✅
    - [BaseEdit](https://github.com/Orbis25/FoundationKit/wiki/Base-Models#baseedit-class) ✅
    - [BaseInput](https://github.com/Orbis25/FoundationKit/wiki/Base-Models#baseinput-class) ✅
    - BaseResponse
  - [Pagination](https://github.com/Orbis25/FoundationKit/wiki/Pagination#pagination) ✅
    - [Paginate](https://github.com/Orbis25/FoundationKit/wiki/Pagination#paginate-class) ✅
    - [PaginationResult](https://github.com/Orbis25/FoundationKit/wiki/Pagination#paginationresult) ✅
  - [Enums](https://github.com/Orbis25/FoundationKit/wiki/Enums#enums) 
    - [MvcCoreNotification](https://github.com/Orbis25/FoundationKit/wiki/Enums#mvccorenotification) ✅
  - [DbContext](https://github.com/Orbis25/FoundationKit/wiki/DbContext) 
    - [FoundationKitDbContext](https://github.com/Orbis25/FoundationKit/wiki/DbContext#foundationkitdbcontext) ✅
    - [FoundationKitIdentityDbContext](https://github.com/Orbis25/FoundationKit/wiki/DbContext#foundationkitidentitydbcontext) ✅
    - Base EF Configuration
  - [Controllers](https://github.com/Orbis25/FoundationKit/wiki/Controllers#controllers) 
    - [ApiCoreController](https://github.com/Orbis25/FoundationKit/wiki/Controllers#apicorecontroller)✅
    - [ApiMapController](https://github.com/Orbis25/FoundationKit/wiki/Controllers#apimapcontroller)✅
    - [MvcCoreController](https://github.com/Orbis25/FoundationKit/wiki/Controllers#mvccorecontroller)✅
    - MvcMapController
- Services
  - Mail Service
  - SecurityKey Service
- Helpers
  - Notification Helper
    - [NotifyHelper for mvc]() ✅
  - Export Excel
  - RSA Encryption / Decryption,
  - Format amounts  
  - MD5 HASH
  - [Extensions](https://github.com/Orbis25/FoundationKit/wiki/Extensions#extensions)
  - [Enum extensions](https://github.com/Orbis25/FoundationKit/wiki/Extensions#enumextension)
  - [Controller extensions](https://github.com/Orbis25/FoundationKit/wiki/Extensions#controllerextensions)
  - Base SecurityApi key Model
  - API key validation with swagger
  - Minimals api extensions
  - ICollection extensions
 - [Others](https://github.com/Orbis25/FoundationKit/wiki/Others)
    - Multi schema migrations ✅
    - Base EF Configurations ✅
    - Tag Pagination
    - Cookie based auth
    - Base response
    - Serilog
    - IApplicationContext


