
# Technical Design Document
`Incremental Game Dengan Firebase`
### PDF version
<a href='https://firebasestorage.googleapis.com/v0/b/dilo---incremental-game-18ef2.appspot.com/o/Class%20and%20Activity%20Diagram%2FTechnical%20Design%20Document.pdf?alt=media&token=bd046f0e-90bc-4047-81e0-e06b1c5ec38a'>Click to read or download PDF!</a>

## Content version history
| Time | ver | author | Changes |
| -----| --- | ------ | ------- |
| 06-10-2021 | 0.0 | faisal | Initial Document |
| 06-10-2021 | 0.1 | faisal | Membuat 2 branch baru untuk save/load `local` dan Save/load cloud `firebase` |
                                  

## Table of Content

## 1. Introduction
Incremental Game, atau bisa disebut juga Game Clicker, adalah video game yang gameplay nya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar atau icon khusus seperti coin yang terdapat pada di game ini dengan berulang kali. Bahkan di game ini dapat meng-klik di beberapa titik seperti di luar area icon coin, Game ini disebut idle karna ketika tidak ada pemain yang beraksi maka game tersebut tetap dalam kondisi berjalan seperti auto collect pada coin.

### 1.1. Purpose & Objective
Game ini `Incremental Game` ditargetkan untuk pemain casual dan santai agar dapat dimainkan di sela-sela aktifitas para pemain. Target utama dalam game ini adalah untuk mendapatkan coin sebanyak-banyaknya dengan cara mengklik/tap. Pemain juga dapat menggunakan upgrade kemampuan yang tersedia.

### 1.2. Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
- Klik/Tap untuk menambah gold (Tap to collect gold)
- Menambah gold secara otomatis sesuai modifiernya ( Auto Collect Gold)
- Membuka dan mengupgrade kemampuan pemain (Unlock Resource)
- Membuat penyimpanan cloud (`firebase`) dan local

##  2. Technical Overview
### 2.1. Target System Requirements
* Platform/OS: Android 4.1 API level 16
* RAM: 512MB

### 2.2. Tools Used

| Users | tool | use |            
| ----- | ---- | --- |
| prog | `Unity Engine` | 2018.3.3f1 |          
| prog | `Java SDK` | JDK & JRE 8 |
| prog | `Visual Studio` | v.2017 |             
| prog | `Firebase SDK` | -            
   
### 2.3. Engines & Middleware
Game ini akan dibuat menggunakan Unity Engine (`Unity2D`) dan Firebase yang digunakan atau di implementasikan sebagai penyimapan cloud (`database`)

### 2.4. File Format

| Type | Extension | Description |
| ---- | --------- | ----------- |
| Asset | `.png` | asset gambar untuk game |          
| Asset | `.ogg` | asset audio untuk game |
| Code | `.cs` | source code C# untuk game |

### 2.5. Technical Code
#### 2.5.1. Technical specification

| Type | Platform | Programming language |
| ---- | -------- | -------------------- |
|`Description` | `Android`| `C#` | 
                   
## 3. Technical Feature
### 3.1. Unlock Resource
Ketika koin yang sudah dimiliki oleh player sudah mencukupi atau lebih besar dari harga setiap resource yang tersedia (yang belum terbuka), maka player dapat membuka (unlock) resource tersebut.

#### 3.1.1. Implementation 1 – Active/Deadactive Game Object
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost akan ter-unlock (terbuka).
    
#### 3.1.2. Selected Implementation
Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya

### 3.2. Tap to Collect Gold
Player dapat men-tap gambar atau icon koin pada layar untuk mendapatkan gold. Banyaknya gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock.

#### 3.2.1. Implementation 1 – Tap Area 
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold.
 
#### 3.2.2. Selected Implementation
Dengan menggunakan Tap Area maka player dapat tap dimana saja asal didalam Tap Area tersebut (tidak harus di gmabar atau icon coin).

### 3.3. Auto Collect Gold
Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)

#### 3.3.1. Implementation 1 –  Game  Manager
Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu ditambahkan ke property total gold pada game manager

#### 3.3.2. Selected Implementation
Selected Implementation 1 yaitu game manager karena belum ada solusi lain pada saat ini

### 3.4. Save data local
Load data dari storage local.

#### 3.4.1. Implementation 1 –  playerPrefs
Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.

#### 3.4.2. Selected Implementation
Selected Implementation 1 yaitu playerPrefs karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

### 3.5. save data cloud
Load data dari storage cloud

#### 3.5.1. Implementation 1 –  FireBase
Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka dapat meload scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.
> Note: Pemain harus terhubung dengan internet ketika meload scene dari cloud storage yang terdapat pada firebase

#### 3.5.2. Selected Implementation
Selected Implementation 1 yaitu firebase karena belum ada solusi lain atau pengalaman lain

## 4. Technical Design
### 4.1. Class Diagram
![](https://github.com/Icankkkk/Implementasi-Firebase/blob/4aa6e900cff1438500df60fd09990dc599383019/wiki-image/classDoagram.png)

### 4.2. Activity Diagram
![](https://github.com/Icankkkk/Implementasi-Firebase/blob/34b8cf7df80e6372d41df78a6d0cc25164ca5ff0/wiki-image/diagramActivity.png)

## 5. Administrative Data
### 5.1. Firebase

## 5. Other Notes
> Modul ini digunakan untuk mengimplementasikan Game Incremental, untuk tugas Studi Independent Agate