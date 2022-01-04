# Incremental Game Technical Design Document
## Content version history
* **Version: 0.0** 
* Time: 04-01-2022
* Author: Meuti
* Changes: Initial Document

## 1	Introduction
Incremental game atau yang biasanya dikenal sebagai clicker game adalah game yang dimainkan hanya dengan aksi sederhana, yaitu mengeklik layer secara terus menerus untuk mendapatkan koin atau poin. Tipe yang seperti ini ada banyak dijumpai di idle game.

### 1.1	Purpose & Objective
Incremental game ditujukan ke pemain casual karena game ini tidak memerlukan waktu yang lama dan bisa dimainkan kapanpun saat senggang. Target utama di game ini adalah merain poin setinggi mungkin serta membuka level dan objek yang ada di game tersebut.

### 1.2	Project Scope
Pada project ini terdapat beberapa komponen yang diimplementasikan:
1. PointerHandler untuk menangkap apakah ada kegiatan tap atau click dari mouse
2. Menambah level apabila poin yang dimiliki player sudah mencukupi
3. 3Membuka tingkatan baru apabila poin yang dimiliki player sudah mencukupi

## 2	Technical Overview
### 2.1	Target System Requirements
**Platform/OS**: Windows
**RAM**: 1GB/1024MB

### 2.2	Tools Used
Unity ver 2018.4.36f1

### 2.3	Engines & Middleware
Game engine yang digunakan adalah Unity dengan versi 2018.4.36f1. Terdapat fitur click yang menggunakan library bawaan dari Unity yaitu IPointerDownHandler.

### 2.4	File Format
1. 
File type: Assets
Extension: .png
Description: Images used in game
2. 
File type: Programming script
Extension: .cs
Description: C# files

### 2.5	Technical Code
#### 2.5.1	Technical specification
* Plaform: Dekstop (Windows OS from Windows7 above)
* Programming Language: C#

## 3	Technical Feature
### 3.1	Incremental by Tap
Fitur ini memperbolehkan pengguna untuk menambah poin atau dalam game ini berupa koin dengan cara mengeklik koin yang berputar secara terus menerus. Pemain juga bisa menambah koin tanpa mengeklik karena nilainya sudah otomatis naik, namun jumlah yang muncul tidak sebanyak apabila pemain mendapatkannya dari klik.
#### 3.1.1	Solution 1  
Membuat script untuk menangkap pergerakan klik dari player.
#### 3.1.2	Selected Implementation
Digunakannya IPointerDownHandler dan UnityEngine.EventSystem pada class TapArea. Dan menentukan nilai collect per second di Update pada file GameManager.cs 

### 3.2	Membuka objek dan level baru 
Ketika player sudah mencapai jumlah koin tertentu, maka player dapat membuka atau unlock objek seperti manager dengan biaya yang telah ditentukan. Pemain juga dapat menambah level dari objek yang telah diunlock untuk menambah jumlah koin yang diperoleh saat player mengeklik.

#### 3.2.1	Solution 1  
Menetapkan objek sebagai resource, kemudian menetapkan cost yang diperlukan untuk unlock resource tersebut, serta menentukan upgrade costnya apabila sudah terunlock.
#### 3.2.3	Selected Implementation
Solusi yang dipilih berada pada class ResourceController.cs yang mana mencakup program untuk unlock dan upgrade objek.

4	Technical Design

4.1	Class Diagram

![Class Diagram](https://github.com/AikaMinami/dilo-incremental-game/blob/master/incrementalgameclassdiagram.png)

4.2	Activity Diagram

![Activity Diagram](https://github.com/AikaMinami/dilo-incremental-game/blob/master/activitydiagram.png)