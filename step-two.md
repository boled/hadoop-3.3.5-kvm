# **Bagian 5: Pengembangan ke Klaster Multi-Node (1 Master, 2 Worker) di KVM**

Untuk mengembangkan instalasi *single-node* pada Bagian 3 menjadi klaster **multi-node (1 Master, 2 Worker)** di KVM, lakukan *cloning* pada VM Ubuntu yang sudah terpasang OpenJDK 8 dan Hadoop 3.3.5, kemudian pisahkan peran daemon HDFS dan YARN antar-node.

## **Topologi dan Pembagian Peran Klaster**

Gunakan jaringan KVM mode **Bridge** atau jaringan virtual terisolasi (virbr0 default KVM pada subnet 192.168.122.0/24) dengan alokasi IP statis berikut:

| Peran Node | Hostname | IP Address (Contoh KVM) | Daemon Aktif (jps) |
| :---- | :---- | :---- | :---- |
| **Master Node** | hadoop-master | 192.168.122.10 | NameNode, SecondaryNameNode, ResourceManager |
| **Worker Node 1** | hadoop-worker1 | 192.168.122.11 | DataNode, NodeManager |
| **Worker Node 2** | hadoop-worker2 | 192.168.122.12 | DataNode, NodeManager |

## **Langkah 1: Cloning VM serta Konfigurasi Hostname dan IP Statis (Semua Node)**

Matikan VM *single-node* sumber terlebih dahulu, lalu lakukan proses *cloning* menjadi dua VM worker baru dari mesin host KVM:

Bash  
sudo virt-clone \--original ubuntu-hadoop-master \--name ubuntu-hadoop-worker1 \--auto-clone  
sudo virt-clone \--original ubuntu-hadoop-master \--name ubuntu-hadoop-worker2 \--auto-clone

Nyalakan ketiga VM. Pada setiap VM, lakukan regenerasi machine-id agar identitas jaringan tidak bentrok dan atur hostname sesuai perannya masing-masing:

Bash  
\# Jalankan di masing-masing VM untuk memperbarui machine-id:  
sudo rm \-f /etc/machine-id && sudo systemd-machine-id-setup

\# Di Master:  
sudo hostnamectl set-hostname hadoop-master  
\# Di Worker 1:  
sudo hostnamectl set-hostname hadoop-worker1  
\# Di Worker 2:  
sudo hostnamectl set-hostname hadoop-worker2

Atur IP statis melalui berkas Netplan (/etc/netplan/\*.yaml) sesuai tabel topologi di atas, lalu terapkan perubahan dengan menjalankan sudo netplan apply.  
**Verifikasi:** Jalankan hostname dan ip \-br a pada ketiga VM untuk memastikan nama host dan IP statis sudah berbeda dan aktif.

## **Langkah 2: Pemetaan Resolusi Nama pada /etc/hosts (Semua Node)**

Edit berkas /etc/hosts di **ketiga VM** (sudo nano /etc/hosts). Beri tanda komentar (\#) pada baris 127.0.1.1 agar daemon Hadoop tidak mengikat layanan ke alamat *loopback*, lalu tambahkan daftar ketiga node:

Plaintext  
127.0.0.1 localhost  
\# 127.0.1.1 ubuntu

192.168.122.10 hadoop-master  
192.168.122.11 hadoop-worker1  
192.168.122.12 hadoop-worker2

**Verifikasi:** Dari terminal hadoop-master, jalankan ping \-c 2 hadoop-worker1 dan ping \-c 2 hadoop-worker2 hingga seluruh paket terkirim tanpa *packet loss*.

## **Langkah 3: Konfigurasi SSH Passwordless dari Master ke Seluruh Node (Khusus Master)**

Node hadoop-master membutuhkan akses SSH tanpa kata sandi untuk menyalakan dan mematikan daemon di seluruh worker. Jalankan perintah berikut dari hadoop-master:

Bash  
ssh-copy-id hadoop-master  
ssh-copy-id hadoop-worker1  
ssh-copy-id hadoop-worker2

**Verifikasi:** Uji koneksi dengan perintah ssh hadoop-worker1 dan ssh hadoop-worker2 dari hadoop-master; sesi login harus berhasil langsung tanpa meminta kata sandi.

## **Langkah 4: Pembersihan Direktori Data HDFS Lama (Semua Node)**

Jika VM sumber sebelumnya sudah pernah menjalankan hdfs namenode \-format pada mode *single-node*, bersihkan direktori penyimpanan pada **ketiga VM** agar tidak terjadi konflik clusterID:

Bash  
stop-yarn.sh  
stop-dfs.sh  
rm \-rf \~/BigData/hadoop-3.3.5/data/namenode/\*  
rm \-rf \~/BigData/hadoop-3.3.5/data/datanode/\*

**Verifikasi:** Jalankan ls \-la \~/BigData/hadoop-3.3.5/data/\* di setiap node dan pastikan folder namenode serta datanode dalam keadaan kosong.

## **Langkah 5: Pembaruan 4 Berkas Konfigurasi XML Hadoop (Master lalu Salin ke Worker)**

Edit keempat berkas konfigurasi berikut di direktori \$HADOOP\_HOME/etc/hadoop/ pada **hadoop-master**:

### **5.1. Konfigurasi core-site.xml**

Arahkan *endpoint* utama HDFS ke hostname hadoop-master:

XML  
\<configuration\>  
    \<property\>  
        \<name\>fs.defaultFS\</name\>  
        \<value\>hdfs://hadoop-master:19000\</value\>  
    \</property\>  
\</configuration\>

### **5.2. Konfigurasi hdfs-site.xml**

Sesuaikan faktor replikasi menjadi 2 mengikuti jumlah worker node (ganti /home/ubuntu jika *username* Linux Anda berbeda):

XML  
\<configuration\>  
    \<property\>  
        \<name\>dfs.replication\</name\>  
        \<value\>2\</value\>  
    \</property\>  
    \<property\>  
        \<name\>dfs.namenode.name.dir\</name\>  
        \<value\>file:///home/ubuntu/BigData/hadoop-3.3.5/data/namenode\</value\>  
    \</property\>  
    \<property\>  
        \<name\>dfs.datanode.data.dir\</name\>  
        \<value\>file:///home/ubuntu/BigData/hadoop-3.3.5/data/datanode\</value\>  
    \</property\>  
\</configuration\>

### **5.3. Konfigurasi mapred-site.xml**

Tambahkan definisi variabel lingkungan *container* YARN agar tugas MapReduce pada worker tidak gagal menemukan HADOOP\_MAPRED\_HOME:

XML  
\<configuration\>  
    \<property\>  
        \<name\>mapreduce.framework.name\</name\>  
        \<value\>yarn\</value\>  
    \</property\>  
    \<property\>  
        \<name\>mapreduce.application.classpath\</name\>  
        \<value\>$HADOO{P}_{H}OME/share/hadoop/mapreduce/*,$HADOOP\_HOME/share/hadoop/mapreduce/lib/\*,$HADOO{P}_{H}OME/share/hadoop/common/*,$HADOOP\_HOME/share/hadoop/common/lib/\*,$HADOO{P}_{H}OME/share/hadoop/yarn/*,$HADOOP\_HOME/share/hadoop/yarn/lib/\*,$HADOO{P}_{H}OME/share/hadoop/hdfs/*,$HADOOP\_HOME/share/hadoop/hdfs/lib/\*\</value\>  
    \</property\>  
    \<property\>  
        \<name\>yarn.app.mapreduce.am.env\</name\>  
        \<value\>HADOOP\_MAPRED\_HOME=\$HADOOP\_HOME\</value\>  
    \</property\>  
    \<property\>  
        \<name\>mapreduce.map.env\</name\>  
        \<value\>HADOOP\_MAPRED\_HOME=\$HADOOP\_HOME\</value\>  
    \</property\>  
    \<property\>  
        \<name\>mapreduce.reduce.env\</name\>  
        \<value\>HADOOP\_MAPRED\_HOME=\$HADOOP\_HOME\</value\>  
    \</property\>  
\</configuration\>

### **5.4. Konfigurasi yarn-site.xml**

Arahkan hostname ResourceManager ke hadoop-master:

XML  
\<configuration\>  
    \<property\>  
        \<name\>yarn.resourcemanager.hostname\</name\>  
        \<value\>hadoop-master\</value\>  
    \</property\>  
    \<property\>  
        \<name\>yarn.resourcemanager.webapp.address\</name\>  
        \<value\>0.0.0.0:8088\</value\>  
    \</property\>  
    \<property\>  
        \<name\>yarn.nodemanager.aux-services\</name\>  
        \<value\>mapreduce\_shuffle\</value\>  
    \</property\>  
    \<property\>  
        \<name\>yarn.nodemanager.env-whitelist\</name\>  
        \<value\>JAVA\_HOME,HADOOP\_COMMON\_HOME,HADOOP\_HDFS\_HOME,HADOOP\_CONF\_DIR,CLASSPATH\_PREPEND\_DISTCACHE,HADOOP\_YARN\_HOME,HADOOP\_MAPRED\_HOME\</value\>  
    \</property\>  
\</configuration\>

Salin seluruh berkas konfigurasi tersebut dari hadoop-master ke kedua worker menggunakan perintah scp:

Bash  
scp \$HADOOP\_HOME/etc/hadoop/\*-site.xml hadoop-worker1:\$HADOOP\_HOME/etc/hadoop/  
scp \$HADOOP\_HOME/etc/hadoop/\*-site.xml hadoop-worker2:\$HADOOP\_HOME/etc/hadoop/

**Verifikasi:** Jalankan cat \$HADOOP\_HOME/etc/hadoop/core-site.xml di hadoop-worker1 dan hadoop-worker2 untuk memastikan isi berkas sudah identik dengan hadoop-master.

## **Langkah 6: Pendaftaran Worker Nodes pada Berkas workers (Khusus Master)**

Buka berkas \$HADOOP\_HOME/etc/hadoop/workers di **hadoop-master**, hapus baris localhost, lalu daftarkan daftar kedua worker:

Plaintext  
hadoop-worker1  
hadoop-worker2

**Verifikasi:** Jalankan cat \$HADOOP\_HOME/etc/hadoop/workers di hadoop-master dan pastikan hanya tercantum hadoop-worker1 dan hadoop-worker2.

## **Langkah 7: Pengaturan Aturan Firewall UFW Internal Klaster (Semua Node)**

Izinkan seluruh lalu lintas internal pada subnet jaringan KVM di **ketiga VM** agar komunikasi internal HDFS (19000, 9866\) dan port dinamis YARN berjalan lancar:

Bash  
sudo ufw allow from 192.168.122.0/24

**Verifikasi:** Jalankan sudo ufw status di ketiga VM untuk memastikan aturan subnet 192.168.122.0/24 berstatus ALLOW.

## **Langkah 8: Inisialisasi NameNode dan Menjalankan Klaster Multi-Node (Khusus Master)**

Lakukan format HDFS **hanya satu kali di hadoop-master**, kemudian jalankan seluruh layanan klaster:

Bash  
hdfs namenode \-format  
start-dfs.sh  
start-yarn.sh

**Verifikasi:**

> 1. Jalankan perintah jps di setiap node:  
   * **hadoop-master:** Menampilkan proses NameNode, SecondaryNameNode, dan ResourceManager.  
   * **hadoop-worker1 & hadoop-worker2:** Masing-masing menampilkan proses DataNode dan NodeManager.  
> 2. Buka Web UI HDFS (\[http\://192.168.122.10:9870\](http\://192.168.122.10:9870)) pada menu **Datanodes** serta Web UI YARN (\[http\://192.168.122.10:8088\](http\://192.168.122.10:8088)) pada menu **Nodes** untuk memastikan hadoop-worker1 dan hadoop-worker2 terdeteksi aktif (**In Service** / **RUNNING**).

