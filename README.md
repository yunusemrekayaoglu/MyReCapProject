# MyReCapProject

**TR:** Araç kiralama (Rent-a-Car) senaryosu için katmanlı mimariyle yazılmış C# konsol uygulaması.
**EN:** A layered-architecture C# console app for a car-rental scenario.

> Durum / Status: eğitim projesi (2021), geliştirme durdu / learning project (2021), no longer developed.

## Mimari / Architecture
```mermaid
flowchart LR
  UI[ConsoleUI] --> B[Business - CarManager]
  B --> D[DataAccess - EfCarDal / InMemory]
  D --> E[Entities - Car, Brand, Color]
  D --> DB[(SQL Server LocalDB)]
```

| Katman / Layer | Sorumluluk / Responsibility |
|---|---|
| `Entities` | Car, Brand, Color varlıkları / entities |
| `DataAccess` | Entity Framework Core (5.0) ve InMemory erişim / data access |
| `Business` | İş kuralları (`CarManager`) / business rules |
| `ConsoleUI` | Konsol arayüzü / console front-end |

## Hızlı Başlangıç / Quick Start
Gereksinim / Requires: .NET 5 SDK (EOL; yükseltme önerilir / upgrade recommended) ve SQL Server LocalDB (`MyReCapProject` veritabanı; Windows).
```bash
dotnet build MyReCapProject.sln
dotnet run --project ConsoleUI
```

## Teknoloji / Tech Stack
C#, .NET 5, Entity Framework Core 5, SQL Server LocalDB.

## Ekran Görüntüsü / Screenshot
_TODO: konsol çıktısı eklenecek / add console output screenshot._

## Lisans / License
[MIT](LICENSE)
