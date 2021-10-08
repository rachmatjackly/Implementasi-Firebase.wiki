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
<p><a href="#template">Template Version history</a><br>
<a href="#contentVersionHistory">Content version history</a><br>
<a href="#toc">Table of Content</a></p>
<ol>
<li><a href="#introduction">Introduction</a></li>
<li>
<a href="#technicalOverview">Technical Overview</a><br>
2.1. <a href="#targetSystem">Target System Requirements</a><br>
2.2. <a href="#toolsUsed">Tools Used</a><br>
2.3. <a href="#enginesAndMiddleware">Engines &amp; Middleware</a><br>
2.4. <a href="#fileFormat">File Format</a><br>
2.5. <a href="#technicalCode">Technical Code</a>
</li>
<li>
<a href="#technicalFeature">Technical Feature</a><br>
3.1. <a href="#unlockResource">Unlock Resource</a><br>
3.2. <a href="#upgradeResource">Upgrade Level Resource</a><br>
3.3. <a href="#autoCollect">Auto-Collect Gold</a><br>
3.4. <a href="#tapGold">Tap to Collect Gold</a><br>
3.5. <a href="#achievement">Achievement</a><br>
3.6. <a href="#localSaveGame">Local Save Game</a><br>
3.7. <a href="#cloudSaveGame">Cloud Save Game</a>
</li>
<li>
<a href="#technicalDesign">Technical Design</a><br>
4.1. <a href="#classDiagram">Class Diagram</a><br>
4.2. <a href="#activityDiagram">Activity Diagram</a>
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
            <td>2020.3.2f1</td>
        </tr>
        <tr>
            <td><strong>Prog</strong></td>
            <td>Firebase SDK</td>
            <td>Firebase Unity SDK</td>
        </tr>
    </tbody>
</table>