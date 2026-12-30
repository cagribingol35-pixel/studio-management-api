# Studio Management API

Pilates/yoga stüdyosu için .NET 10 Web API: salonlar, eğitmenler, ders türleri,
oturumlar, üyeler ve aidatlar.

## Kaynak

Temel kod, dersin örnek reposundan alınmıştır:
[goncakoprulu/studio-management-api](https://github.com/goncakoprulu/studio-management-api)
(commit `54ed8bb`). Ayrıntılı ders anlatımı aynı repodan gelen
[studio-management-api/README.md](studio-management-api/README.md) dosyasındadır.

Bu repoda eklenen: `Supabase` paketi ve `Program.cs` içindeki `Supabase.Client` kaydı.

## Çalıştırma

[.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) gerekir.

```sh
cd studio-management-api
dotnet run --launch-profile http
```

Swagger: http://localhost:5050/swagger

Varsayılan olarak bellekteki örnek veriyle çalışır; API kapanınca değişiklikler sıfırlanır.

## Supabase ayarları

Adres ve anahtarlar repoya yazılmaz, user-secrets içinde tutulur:

```sh
dotnet user-secrets set "Supabase:Url" "<proje-adresi>"
dotnet user-secrets set "Supabase:Key" "<anahtar>"
```
