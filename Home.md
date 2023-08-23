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
- [Repositories]()
  - [Repository Pattern](#repository-pattern) ✅
  - [Repository Pattern with AutoMapper]() ✅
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
  - [BaseModels]() 
    - [BaseModel](#base-model) ✅
    - [BaseOutput]() ✅
    - [BaseEdit]() ✅
    - [BaseInput]() ✅
    - BaseResponse
  - [Pagination]() ✅
    - [Paginate](#paginate) ✅
    - [PaginationResult](#paginate) ✅
  - [Enums]() 
    - [MvcCoreNotification]() ✅
  - [DbContext]() 
    - [FoundationKitDbContext]() ✅
    - [FoundationKitIdentityDbContext]() ✅
    - Base EF Configuration
  - [Controllers]() 
    - [ApiCoreController](#core-api-controllers)✅
    - [ApiMapController](#core-api-controllers)✅
    - [MvcCoreController](#core-api-controllers)✅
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
- Extensions
  - Enum extensions 
    - [GetAttribute](#GetAttribute) ✅
  - Controller extensions
    -  [SendNotification]()✅
  - Base SecurityApi key Model
  - API key validation with swagger
  - Minimals api extensions
  - ICollection extensions
 - Others
    - Cookie based auth
    - Base response
    - Serilog
    - IApplicationContext
