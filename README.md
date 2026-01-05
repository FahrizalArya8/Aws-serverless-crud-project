Proyek ini menunjukkan cara menggunakan satu fungsi Lambda (ditulis dalam Node.js) untuk merespons beberapa panggilan API Gateway guna memanipulasi data di DynamoDB. Kami memperlihatkan cara mengirim data dari API Gateway ke fungsi Lambda, yang kemudian memeriksa panggilan API mana yang dipicu oleh pengguna. Fungsi tersebut selanjutnya melakukan tindakan yang diinginkan menggunakan metode CRUD di DynamoDB.

Mobile Backend untuk Lambda.

Prasyarat:
Buat peran IAM bernama “Lambda-role” dan tetapkan kebijakan (policy) AWSLambdaFullAccess dan AmazonDynamoDBFullAccess.

Buat pengguna (user) dan tetapkan kebijakan AWSLambdaFullAccess dan AmazonDynamoDBFullAccess kepadanya.

Langkah-langkah Terperinci:
1. Unduh kode.

2. Konfigurasi dan Buat Tabel. Edit file app_config.json untuk menyertakan access key dan secret key Anda, serta ubah region dan endpoint DynamoDB.

Buat tabel di DynamoDB. Ikuti instruksi di sini: http://docs.aws.amazon.com/amazondynamodb/latest/gettingstartedguide/GettingStarted.NodeJs.01.html

Jalankan file createMoviesTable.js ATAU Gunakan CLI dengan input berikut:

Bash

aws dynamodb create-table 
--cli-input-json file://movies-table.json 
--region us-west-2 
--provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
Catatan:

File movies-table.json ada di dalam arsip kode.

Tabel harus dibuat sebelum menyelesaikan sisa tutorial ini.

Jika menggunakan CLI, pengguna haruslah pengguna yang memiliki peran untuk DDB & Lambda.

3. Kompres File. Zip file proyek tersebut.

4. Buat fungsi Lambda baru.

a. Pilih NodeJs4.3 sebagai platform.

b. Masukkan nama untuk fungsi Anda.

c. Pilih Upload zip untuk tipe entri kode.

d. Ubah Handler menjadi – movies-dynamodb.handler.

e. Untuk role – Pilih existing role (peran yang sudah ada).

f. Existing role – pilih peran “Lambda-role” yang dibuat pada langkah Prasyarat (1).

g. Tinjau dan Buat Fungsi (Create Function).

h. Uji fungsi dengan mengklik tombol “test” dan masukkan data berikut sebagai body:

JSON

{
  "method": "POST",
  "body" : { "title": "Godzilla vs. Dynamo", "year": "2016", "info": "New from AWS Films, starring Andy Jassy."},
  "headers": {
      },
  "queryParams": {
      },
  "pathParams": {
      }, 
  "resourcePath": "/add-movie"
}
5. Buat endpoint di API Gateway.

a. Tambahkan resource - /movies

b. Buat metode – GET

i. Atur Content Type – application/json

ii. Salin file requestTemplate.vel dan tempel ke bagian generate template.

iii. Uji (Test).

c. Tambahkan resource - /add-movie

d. Buat metode – POST

i. Atur Content Type – application/json

ii. Salin file requestTemplate.vel dan tempel ke bagian generate template.

e. Uji (Test).

6. Lihat Log. Anda dapat melihat log pada halaman Uji (Test page) fungsi Lambda Anda.
