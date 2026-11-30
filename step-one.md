# **BAB 5\. INSTALASI HADOOP 3.3.5 DI LINUX UBUNTU (KVM)**

## **Adaptasi Modul Praktikum Infrastruktur Big Data**

---

# **Bagian 1: Tujuan dan Indikator Pembelajaran**

## **Tujuan Pembelajaran**

Mahasiswa mampu mengevaluasi dan memilih solusi penyimpanan big data yang sesuai dengan kebutuhan pemrosesan.

## **Indikator Capaian**

1. Mahasiswa memahami Infrastruktur Big Data.  
2. Mahasiswa memahami konsep komputasi Paralel.  
3. Mahasiswa memahami konsep Map and Reduce.

---

# **Bagian 2: Persiapan Lingkungan VM KVM & Perbedaan Utama dari Windows 10**

## **Spesifikasi VM KVM Disarankan**

* **Sistem Operasi:** Ubuntu Server atau Desktop 22.04 LTS / 24.04 LTS (64-bit)  
* **CPU:** Minimal 2 vCPU  
* **Memori (RAM):** Minimal 4 GB  
* **Penyimpanan:** 25–30 GB (Disk Bus: VirtIO)  
* **Jaringan:** Konfigurasi Bridge (agar VM menerima IP lokal langsung dari router/LAN) atau NAT dengan aturan Port Forwarding untuk mengakses Web UI Hadoop dari mesin host.

## **Perbandingan Instalasi: Windows 10 vs Linux Ubuntu (KVM)**

| Aspek / Fitur | Windows 10 | Linux Ubuntu (KVM) |
| :---- | :---- | :---- |
| **Ekstraksi Arsip** | Memerlukan aplikasi pihak ketiga seperti WinRAR atau 7-Zip. | Cukup menggunakan perintah bawaan terminal `tar`. |
| **Biner IO Asli (Native Binary)** | Membutuhkan berkas biner tambahan `winutils.exe` dan `hadoop.dll`. | Berjalan *native* di atas sistem operasi POSIX/Linux tanpa `winutils`. |
| **Komunikasi Daemon** | Menjalankan skrip batch `.cmd` secara lokal. | Memerlukan OpenSSH Server dan konfigurasi SSH tanpa kata sandi (*passwordless*). |
| **Variabel Lingkungan** | Diatur melalui GUI *System Properties* dengan sintaks `%HADOOP_HOME%`. | Diatur melalui berkas teks `~/.bashrc` dengan sintaks `$HADOOP_HOME`. |
| **Konfigurasi Java** | Mengedit `hadoop-env.cmd` (menggunakan format jalur DOS short-name `PROGRA~2`). | Mengedit `hadoop-env.sh` dengan jalur standar `/usr/lib/jvm/java-8-openjdk-amd64`. |
| **Skrip & Monitoring** | Menjalankan `start-dfs.cmd` dan `start-yarn.cmd`. | Menjalankan `start-dfs.sh` dan `start-yarn.sh` serta monitoring proses dengan `jps`. |

---

# **Bagian 3: Langkah-Langkah Instalasi Hadoop 3.3.5 di Linux Ubuntu (KVM)**

## **Langkah 1: Pembaruan Sistem dan Instalasi Java JDK 8 serta OpenSSH**

Jalankan perintah berikut pada terminal Ubuntu untuk memperbarui repositori dan memasang OpenJDK 8 beserta paket SSH:

```
sudo apt update && sudo apt upgrade -y
sudo apt install -y openjdk-8-jdk openssh-server openssh-client wget tar nano
```

Verifikasi instalasi Java dengan menjalankan perintah berikut:

```
java -version
```

Pastikan keluaran menunjukkan versi OpenJDK 8:  
`openjdk version "1.8.0_xxx"`

## **Langkah 2: Konfigurasi SSH Passwordless ke Localhost**

Hadoop menggunakan SSH untuk mengelola daemon HDFS dan YARN secara otomatis. Aktifkan layanan SSH dan buat kunci RSA tanpa passphrase:

```
sudo systemctl enable --now ssh
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys
```

Uji koneksi SSH ke localhost:

```
ssh localhost
```

Ketik `yes` jika muncul konfirmasi fingerprint, lalu ketik `exit` untuk kembali ke sesi utama terminal.

## **Langkah 3: Unduh dan Ekstrak Paket Biner Hadoop 3.3.5**

Buat direktori kerja `~/BigData`, unduh arsip resmi Hadoop 3.3.5, dan ekstrak paket tersebut:h  
mkdir \-p \~/BigData  
cd \~/BigData  
wget https\://archive.apache.org/dist/hadoop/common/hadoop-3.3.5/hadoop-3.3.5.tar.gz  
tar \-xzvf hadoop-3.3.5.tar.gz

````

Verifikasi hasil ekstraksi dengan memastikan direktori `~/BigData/hadoop-3.3.5` telah berhasil dibuat.

### Langkah 4: Konfigurasi Environment Variables (~/.bashrc)
Buka berkas konfigurasi shell `~/.bashrc`:

```bash
nano ~/.bashrc
````

Tambahkan baris variabel lingkungan berikut pada bagian paling bawah berkas:

```
# Hadoop 3.3.5 & Java Environment Variables
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export HADOOP_HOME=$HOME/BigData/hadoop-3.3.5
export HADOOP_INSTALL=$HADOOP_HOME
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin
export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib/native"
```

Simpan berkas (`Ctrl+O`, `Enter`, lalu `Ctrl+X`), muat ulang konfigurasi, dan verifikasi variabel lingkungan:h  
source \~/.bashrc  
hadoop version

````

Pastikan informasi versi `Hadoop 3.3.5` tampil pada terminal.

### Langkah 5: Atur JAVA_HOME pada hadoop-env.sh
Buka berkas `$HADOOP_HOME/etc/hadoop/hadoop-env.sh`:

```bash
nano $HADOOP_HOME/etc/hadoop/hadoop-env.sh
````

Cari baris `# export JAVA_HOME=`, hapus tanda pagar `#`, lalu sesuaikan jalurnya menjadi:

```
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

Simpan dan tutup editor text.

## **Langkah 6: Konfigurasi Berkas XML Klaster Hadoop**

Seluruh berkas konfigurasi berada di dalam direktori `$HADOOP_HOME/etc/hadoop/`.

### **6.1. Konfigurasi core-site.xml**

Edit berkas `$HADOOP_HOME/etc/hadoop/core-site.xml` dan sesuaikan elemen `<configuration>`:

```
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://0.0.0.0:19000</value>
    </property>
</configuration>
```

### **6.2. Konfigurasi hdfs-site.xml**

Buat direktori penyimpanan metadata NameNode dan blok data DataNode terlebih dahulu:

```
mkdir -p ~/BigData/hadoop-3.3.5/data/namenode
mkdir -p ~/BigData/hadoop-3.3.5/data/datanode
```

Periksa jalur home pengguna dengan `echo $HOME` (misalnya `/home/ubuntu`), lalu edit `$HADOOP_HOME/etc/hadoop/hdfs-site.xml` (sesuaikan jalur `/home/ubuntu` dengan username sistem Anda):

```
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
    <property>
        <name>dfs.namenode.name.dir</name>
        <value>file:///home/ubuntu/BigData/hadoop-3.3.5/data/namenode</value>
    </property>
    <property>
        <name>dfs.datanode.data.dir</name>
        <value>file:///home/ubuntu/BigData/hadoop-3.3.5/data/datanode</value>
    </property>
</configuration>
```

### **6.3. Konfigurasi mapred-site.xml**

Edit berkas `$HADOOP_HOME/etc/hadoop/mapred-site.xml`:

```
<configuration>
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
    <property>
        <name>mapreduce.application.classpath</name>
        <value>$HADOOP_HOME/share/hadoop/mapreduce/*,$HADOOP_HOME/share/hadoop/mapreduce/lib/*,$HADOOP_HOME/share/hadoop/common/*,$HADOOP_HOME/share/hadoop/common/lib/*,$HADOOP_HOME/share/hadoop/yarn/*,$HADOOP_HOME/share/hadoop/yarn/lib/*,$HADOOP_HOME/share/hadoop/hdfs/*,$HADOOP_HOME/share/hadoop/hdfs/lib/*</value>
    </property>
</configuration>
```

### **6.4. Konfigurasi yarn-site.xml**

Edit berkas `$HADOOP_HOME/etc/hadoop/yarn-site.xml`:

```
<configuration>
    <property>
        <name>yarn.resourcemanager.hostname</name>
        <value>localhost</value>
    </property>
    <property>
        <name>yarn.resourcemanager.webapp.address</name>
        <value>0.0.0.0:8088</value>
    </property>
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
    <property>
        <name>yarn.nodemanager.env-whitelist</name>
        <value>JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME</value>
    </property>
</configuration>
```

## **Langkah 7: Inisialisasi (Format) Sistem Berkas HDFS**

Lakukan format NameNode sebelum menjalankan layanan Hadoop untuk pertama kali:

```
hdfs namenode -format
```

Pastikan terdapat pemberitahuan `Storage directory .../data/namenode has been successfully formatted` dengan status keluar `0`.

## **Langkah 8: Menjalankan Daemon HDFS dan YARN serta Verifikasi Proses**

Jalankan seluruh daemon Hadoop menggunakan skrip shell berikut:h  
start-dfs.sh  
start-yarn.sh

````

Periksa daftar daemon Java yang sedang berjalan menggunakan perintah:

```bash
jps
````

Pastikan kelima proses utama berikut terdaftar dan aktif:

* `NameNode`  
* `DataNode`  
* `SecondaryNameNode`  
* `ResourceManager`  
* `NodeManager`

## **Langkah 9: Akses Antarmuka Web (Web UI) dan Konfigurasi Firewall UFW**

Jika firewall UFW aktif pada Ubuntu VM, buka port yang diperlukan oleh Hadoop:

```
sudo ufw allow 9870/tcp
sudo ufw allow 9864/tcp
sudo ufw allow 8088/tcp
sudo ufw allow 19000/tcp
```

Periksa alamat IP VM dengan perintah ip \-br a. Akses portal web berikut melalui peramban (ganti localhost dengan IP VM jika diakses dari mesin host):

* **Antarmuka NameNode HDFS:** `http://localhost:9870/dfshealth.html#tab-overview`  
* **Antarmuka DataNode HDFS:** `http://localhost:9864/datanode.html`  
* **Antarmuka ResourceManager YARN:** `http://localhost:8088`

## **Langkah 10: Menghentikan Daemon HDFS dan YARN**

Untuk menghentikan layanan klaster secara aman sebelum melakukan penutupan sistem (*shutdown*) VM KVM:

```
stop-yarn.sh
stop-dfs.sh
```

Jalankan perintah `jps` kembali untuk memastikan seluruh daemon Hadoop telah nonaktif.

---

# **Bagian 4: Troubleshooting Singkat Lingkungan Linux Ubuntu (KVM)**

## **1\. `Permission denied (publickey)` saat Menjalankan Skrip**

* **Penyebab:** Layanan SSH belum berjalan atau kunci publik belum terdaftar dengan benar.  
* **Solusi:** Pastikan service SSH aktif (`sudo systemctl status ssh`). Pastikan isi `~/.ssh/id_rsa.pub` sudah dimasukkan ke `~/.ssh/authorized_keys` dan atur izin akses berkas menggunakan `chmod 0600 ~/.ssh/authorized_keys`.

## **2\. DataNode Tidak Muncul pada Output `jps`**

* **Penyebab:** Ketidakcocokan `clusterID` antara NameNode dan DataNode akibat melakukan format ulang NameNode tanpa membersihkan direktori data.  
* **Solusi:** Hapus isi direktori `~/BigData/hadoop-3.3.5/data/datanode/current` agar DataNode membuat `clusterID` baru yang sesuai saat skrip dijalankan ulang.

## **3\. Web UI Tidak Dapat Diakses dari Host KVM**

* **Penyebab:** Mode jaringan VM tidak tepat atau port terhalang oleh firewall UFW.  
* **Solusi:** Pastikan interface VM menggunakan mode *Bridge* (atau *Port Forwarding* jika menggunakan *NAT*). Pastikan port `9870`, `9864`, dan `8088` telah diizinkan melalui UFW (`sudo ufw status`).

