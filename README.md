# sql: Windows Forms ile SQL Server CRUD Uygulaması

ADO.NET kullanarak SQL Server'daki `Personel` ve `KitapMagzasi` veritabanlarıyla çalışan bir Windows Forms uygulaması.

## Özellikler

- `calisanlar` tablosunu `DataGridView` içinde listeleme
- Parametreli sorgularla (`@p1`, `@p2`...) kayıt ekleme
- Typed DataSet kullanımı

## Teknolojiler

C# · Windows Forms · ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataAdapter`) · SQL Server

## Çalıştırma

1. Depoyu klonla: `git clone https://github.com/Mehmet4602can/sql.git`
2. SQL Server'da `Personel` veritabanını ve `calisanlar` tablosunu oluştur.
3. `Form1.cs` ve `App.config` içindeki bağlantı cümlesini (`Data Source=...`) kendi sunucu adına göre düzenle.
4. `sql.sln` dosyasını Visual Studio ile aç ve çalıştır.
