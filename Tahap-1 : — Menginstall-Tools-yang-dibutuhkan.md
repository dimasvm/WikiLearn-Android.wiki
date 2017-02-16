Dalam membuat aplikasi Android, ada beberapa tools (alat perang :D :D) yang harus kamu siapkan di komputer/laptop kamu. Berikut beberapa tools yang harus/wajib diinstall.


***


## 1. Install JDK

_Hal pertama_ yang harus kamu lakukan jika ingin mengembangkan Aplikasi Android ialah menginstall JDK. Apa itu JDK ?  


> JDK (Java Development Kit) ialah sebuah perangkat lunak yang digunakan untuk melakukan proses kompilasi dari kode java ke bytecode yang dapat dimengerti dan dapat dijalankan oleh JRE (Java Runtime Envirotment).

Mungkin kalau bagi pemula, kamu sedikit bingung (bukan sedikit lagi, udah sepenuhnya bingung :D) — dengan penjelasan arti JDK diatas. 


Baik begini saya jelaskan,,,  


Aplikasi Android itu di bangun dengan memakai Bahasa Pemrograman Java. Nah, karena pakai bahasa Java, maka untuk bisa memakai bahasa Java, dikomputer kita harus diiinstall JDK, dimana JDK ini berisi JVM (Java Virtual Machine), compiler dan source code yang dibutuhkan untuk dipakai/dirangkai kodenya sedemikian rupa untuk dijadikan aplikasi. 
Adapun cara install JDK ialah :


### Untuk Pengguna Windows OS

Download file JDK disini : http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* — Pilih windows versi bit 32 atau 64 sesuai dengan komputer/laptop kamu.
* — Setelah itu, install seperti biasa file .exe dari JDK.


### Untuk Pengguna Linux OS

Buka aplikasi terminal, ketikkan perintah berikut :

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

Saat tulisan ini dimuat, versi JDK saat ini sudah masuk versi yang ke-8. 


## 2. Install Android SDK & Android Studio

Setelah menginstall JDK, tool selanjutnya yang harus kamu siapin ialah :

* --Android Studio : Aplikasi IDE untuk membangun aplikasi Android yang disarankan oleh Google. Ada juga IDE lain selain android studio, yaitu Eclipse.
* --Android SDK : Berupa kumpulan package-package code android yang diperlukan untuk keperluan membangun aplikasi.

Namun, versi Android Studio saat ini sudah include Android SDK. Disaat menginstall Android Studio, maka akan otomatis Android SDK juga akan terinstall bersama Android Studio. Jika memiliki update-an dari Android SDK, maka dari wizard Android Studio akan menampilkan permintaan download yang terbaru.