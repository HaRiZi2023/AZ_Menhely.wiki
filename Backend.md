# Backend alkalmazás fejlesztői weboldala

## Table of Contents

- [README](#readme)
- [Installation](#installation)
- [Swagger](#swagger)

## README

Ajánljuk, hogy olvassa el a Backend tárhelyrész README.md fájlját, amely tartalmazza a projekt általános áttekintését és további fontos információkat.

* [README.md](https://github.com/HaRiZi2023/AZ_Menhely/blob/main/Backend/README.md)

## Installation

1. Composer telepítés
   
   `composer install`
   
2. Environment másolása:
   
   `cp .env.example .env`

3. Artisan telepítés:

   `php artisan install`

4. App key generálása:

   `php artisan generate:key`

5. Fejlesztői szerver indítása:

   `php artisan serve`

6. Swagger dokumentáció újragenerálása

   `php artisan l5-swagger:generate`

## Swagger

- /api/documentation oldalon elérhető a swagger UI
- Swagger dokumentáció /storage/api-docs/api-docs.json fájlban érhető el.