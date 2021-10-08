# Technical Design Document
Incremental Game with Implementasi Firebase

***
## Content version history
<table role="table">
    <thead> 
        <tr><th>Time</th> 
        <th>Ver</th>
        <th>Author</th>
        <th>Changes</th>
    </tr></thead>
    <tbody>
        <tr>
            <td>08-10-2021</td>
            <td>0.0</td>
            <td>rachmatjackly</td>
            <td>Initial document</td>
        </tr>
    </tbody>
</table>

***
## Table of Content
<p><a href="#">Template Version history</a><br>
<a href="#">Content version history</a><br>
<a href="#">Table of Content</a></p>
<ol>
<li><a href="#">Introduction</a></li>
<li>
<a href="#">Technical Overview</a><br>
2.1. <a href="#">Target System Requirements</a><br>
2.2. <a href="#">Tools Used</a><br>
2.3. <a href="#">Engines &amp; Middleware</a><br>
2.4. <a href="#">File Format</a><br>
2.5. <a href="#">Technical Code</a>
</li>
<li>
<a href="#">Technical Feature</a><br>
3.1. <a href="#">Unlock Resource</a><br>
3.2. <a href="#">Upgrade Level Resource</a><br>
3.3. <a href="#">Auto-Collect Gold</a><br>
3.4. <a href="#">Tap to Collect Gold</a><br>
3.5. <a href="#">Achievement</a><br>
3.6. <a href="#">Local Save Game</a><br>
3.7. <a href="#">Cloud Save Game</a>
</li>
<li>
<a href="#">Technical Design</a><br>
4.1. <a href="#">Class Diagram</a><br>
4.2. <a href="#">Activity Diagram</a>
</li>
<li>
<a href="#administrativeData">Administrative Data</a><br>
5.1. <a href="#firebase">Firebase</a>
</li>
<li><a href="#notes">Other Notes</a></li>
</ol>

***
## 1. Introduction
Incremental Game adalah sebuah game dimana player mendapatkan Gold secara otomatis atau melakukan tap-tap pada koin. Game ini akan mengimplementasikan konsep Singleton dalam Object Oriented Programming (OOP) dan menggunakan Firebase untuk dapat menyimpan data ke storage cloud.

### 1.1. Purpose & Objective
Incremental Game ditargetkan untuk pemain casual yang tidak ingin bermain terlalu sering melainkan hanya untuk menghabiskan waktu. Kategori permainan ini adalah Game Idle dimana pemain tidak perlu melakukan apapun untuk bermain. Permainan ini bertujuan untuk meng-upgrade setiap resource yang ada untuk meningkatkan level-nya dan mendapatkan gold lebih banyak dari resource tersebut dengan jumlah yang sesuai level dari resource-nya.

### 1.2 Project Scope
Pada permainan ini akan diimplementasikan beberapa fitur yaitu :
<ul>
<li><em>Unlock resource</em></li>
<li><em>Upgrade level resource</em></li>
<li><em>Auto-collect gold</em></li>
<li><em>Tap to collect gold</em></li>
<li><em>Achievement</em></li>
<li><em>Local save game</em></li>
<li><em>Cloud save game</em></li>
</ul>

***
## 2. Technical Overview
### 2.1 Target System Requirements
Platform/OS: Android 4.1 API Level 16
RAM: 512MB

### 2.2 Tool Used
<table role="table">
    <thead> 
        <tr><th>Users</th> 
        <th>Tool</th>
        <th>Use</th>
    </tr></thead>
    <tbody>
        <tr>
            <td><strong>Prog</strong></td>
            <td>Java SDK</td>
            <td>jdk_v1.8.0_291 and jre_v1.8.0_291-b10</td>
        </tr>
        <tr>
            <td><strong>Prog</strong></td>
            <td>Android SDK</td>
            <td>Android API Level 30</td>
        </tr>
        <tr>
            <td><strong>Prog</strong></td>
            <td>Unity</td>
            <td>2018.3.4</td>
        </tr>
        <tr>
            <td><strong>Prog</strong></td>
            <td>Firebase SDK</td>
            <td>Firebase Unity SDK</td>
        </tr>
    </tbody>
</table>

### 2.3 Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine. UI dalam game pun akan menggunakan fitur Canvas UI dari Unity untuk mempermudah pengerjaan. Untuk fitur save cloud akan menggunakan Firebase yang diakses dengan library dari Firebase Unity SDK.

### 2.4 File Format
<table role="table">
    <tbody>
        <tr>
            <td><strong>Assets</strong></td>
            <td>.png</td>
            <td>Images used in game</td>
        </tr>
        <tr>
            <td><strong>Code script</strong></td>
            <td>.cs</td>
            <td>Game script</td>
        </tr>
    </tbody>
</table>

### 2.5 Technical Code
### 2.5.1 Technical Specification
<table role="table">
    <tbody>
        <tr>
            <td><strong>Platform :</strong></td>
            <td>Android</td>
        </tr>
        <tr>
            <td><strong>Programming Language</strong></td>
            <td>C#</td>
        </tr>
    </tbody>
</table>

***
## 3. Technical Feature
### 3.1 Unlock Resource
Resource dalam game ini ada 4 macam yaitu:
<ul>
<li>Click</li>
<li>Pegawai Magang</li>
<li>Pegawai Tetap</li>
<li>Manager</li>
</ul>
Semua resource dapat di-unlock kecuali resource pertama, yaitu "Click" karena resource ini akan available pada saat pertama kali game dimulai. Resource dapat di-unlock sesuai dengan harga unlock-nya.

### 3.1.1 Implementation 1 - Active/Deactive Game Object
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.
### 3.1.2 Selected Implementation
Fitur unlock resource akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya.

### 3.2 Upgrade Level Resource
Setiap resource dapat diupgrade level-nya sehingga gold yang didapatkan dari resource itu lebih banyak

### 3.2.1 Implementation 1 - Private Property
Tingkat level disimpan di dalam property pada kelas masing-masing resource dengan access private. Setiap button "Upgrade" diklik maka level dinaikkan satu.
### 3.2.2 Selected Implementation
Menggunakan private property sehingga level tidak dapat diubah oleh kelas lain.

### 3.3 Auto-Collect Gold
Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)

### 3.3.1 Implementation 1 - Game Manager
Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager.
### 3.3.2 Selected Implementation
Karena property total gold memiliki access private maka eksekusi auto-collect harus dilakukan di dalam Game Manager.

### 3.4 Tap to Collect Gold
Player dapat men-tap ikon koin pada layar untuk mendapatkan gold lebih banyak. Banyaknya gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock. Output setiap resource dihitung dengan rumus
BaseOutput * level.

### 3.4.1 Implementation 1 - Tap Area
Membuat game object Tap Area yang mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold. Kemudian tambahkan event listener OnPointerDown
### 3.4.2 Selected Implementation
Dengan menggunakan Tap Area maka player tidak harus tap koin dengan sangat akurat, dengan begitu player dapat tap dimana saja asal didalam Tap Area tersebut.

### 3.5 Achievement
Player akan mendapatkan achievement setiap kali unlock resource baru.

### 3.5.1 Implementation 1 - Achievement Singleton Class
Buat singleton untuk meng-handle ketika player unlock resource baru.
### 3.5.2 Selected Implementation
Untuk meng-handle achievement hanya diperlukan satu instance saja, oleh karena itu gunakan singleton.

### 3.6 Local Save Game
Semua progress player akan disimpan di sebuah file save game, sehingga ketika game keluar progress tidak di-reset.

### 3.6.1 Implementation 1 - PlayerPrefs
PlayerPrefs dapat digunakan untuk menyimpan save game.
### 3.6.2 Implementation 2 - File
Buat file save game secara manual sehingga dapat dienkripsi dengan metode apapun.
### 3.6.3 Selected Implementation
Save game akan menggunakan PlayerPrefs, karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

### 3.7 Cloud Save Game
Save game lokal akan dikirim ke server cloud.

#### 3.7.1 Implementation 1 - Firebase
File save game akan dikirim ke Storage Firebase. Implementasi ini memerlukan Firebase Unity SDK.
#### 3.7.2 Implementation 2 - Amazon S3 Bucket
File save game akan disimpan di cloud storage Amazon S3 Bucket
#### 3.7.3 Selected Implementation
File save game akan disimpan di Storage Firebase, karena lebih mudah implementasinya serta Firebase sudah didesain untuk digunakan oleh aplikasi mobile.

## 4. Technical Design
### 4.1 Class Diagram
<p><img src="https://camo.githubusercontent.com/c90473b85165b9d52b2ba3c786c437e39d2b15aac9b898a822981bf1c2fd817a/68747470733a2f2f692e696d6775722e636f6d2f6c6f61686258662e6a7067" alt="Class Diagram" data-canonical-src="https://i.imgur.com/loahbXf.jpg"></p>

### 4.2 Activity Diagram
<p><img src="https://camo.githubusercontent.com/1aecd718975b2cfcc4bb7a0f86cbad117dffaa920efa08f937d9d48f5fcadfff/68747470733a2f2f692e696d6775722e636f6d2f51495649784f352e6a7067" alt="Activity Diagram" data-canonical-src="https://i.imgur.com/QIVIxO5.jpg"></p>

## 5. Administrative Data
### 5.1 Firebase
<table role="table">
    <tbody>
        <tr>
            <td><strong>Email</strong></td>
            <td>information@gmail.com</td>
        </tr>
    </tbody>
</table>

## 6. Other Notes
Terimakasih sudah berkunjung..