# <h1 align="center">Laporan Praktikum Modul 13 - Multi Linked List</h1>
<p align="center">Arbi Ramadhan - 109082500114</p>

## Dasar Teori

### A. Pengertian Multi Linked List<br/>
Multi linked list adalah kumpulan list yang berbeda tetapi saling berhubungan [1][2]. Setiap elemen pada multi linked list dapat membentuk list tersendiri, sehingga umumnya terdapat list induk dan list anak [1]. Elemen pada list induk menunjuk pada satu list anak, sehingga setiap elemen induk memiliki kumpulan anak yang terpisah dari anak elemen induk lainnya [1]. Pada contoh di modul, list induknya adalah list pegawai dan list anaknya adalah list anak dari setiap pegawai [1]. Keduanya berbentuk doubly linked list, yaitu setiap elemen memiliki pointer next dan prev [1][3].


### B. Struktur ADT Multi Linked List<br/>
Pada representasi pointer, ADT multi linked list memiliki dua jenis elemen dan dua jenis list. Elemen anak menyimpan info, next, dan prev. List anak menyimpan first dan last dari elemen anak. Elemen induk menyimpan info, list anak (lanak), next, dan prev. List induk menyimpan first dan last dari elemen induk [1].

Contoh deklarasi:
```C++
struct elemen_list_anak {
    infotypeanak info;
    address_anak next;
    address_anak prev;
};
struct listanak {
    address_anak first;
    address_anak last;
};
struct elemen_list_induk {
    infotypeinduk info;
    listanak lanak;
    address next;
    address prev;
};
struct listinduk {
    address first;
    address last;
};
```

### C. Operasi dalam Multi Linked List
#### 1. Penyisipan (*Insert*)
- Penyisipan elemen anak: elemen induknya harus diketahui terlebih dahulu, sehingga induk dicari menggunakan `findElm`. Setelah itu, elemen anak baru dimasukkan ke list anak milik induk tersebut, misalnya pada posisi terakhir (*insert last*) [1].
- Penyisipan elemen induk: dilakukan dengan cara yang sama seperti pada singly, doubly, dan circular linked list [1].

#### 2. Penghapusan (*Delete*)
- Penghapusan elemen anak: induknya juga harus diketahui terlebih dahulu. Setelah itu, elemen anak dihapus dari list anak milik induk tersebut, misalnya elemen terakhir (*delete last*) [1].
- Penghapusan elemen induk: ketika elemen induk dihapus, seluruh anak milik induk tersebut juga harus dihapus [1].

### D. Primitif dalam Multi Linked List
Primitif pada multi linked list dibuat untuk list induk dan list anak, dengan nama primitif list anak diberi akhiran Anak [1]. Primitif yang terdapat pada modul adalah sebagai berikut:
#### 1. `ListEmpty()` dan `ListEmptyAnak()`
#### 2. `CreateList()` dan `CreateListAnak()`
#### 3. `alokasi()` dan `alokasiAnak()`, serta `dealokasi()` dan `dealokasiAnak()`
#### 4. `findElm()`, `fFindElm()`, dan `findBefore()`
#### 5. `insertFirst()`, `insertAfter()`, dan `insertLast()`, beserta operasi insert untuk anak
#### 6. `delFirst()`, `delLast()`, `delAfter()`, dan `delP()`, beserta operasi delete untuk anak
#### 7. `printInfo()`, `nbList()`, dan `delAll()`

## Guided 

### 1. ...

```C++
source code guided 1
```
penjelasan singkat guided 1

### 2. ...

```C++
source code guided 2
```
penjelasan singkat guided 2

### 3. ...

```C++
source code guided 3
```
penjelasan singkat guided 3

## Unguided 

### 1. (isi dengan soal unguided 1)

```C++
source code unguided 1
```
### Output Unguided 1 :

##### Output 1
![Screenshot Output Unguided 1_1](https://github.com/(username github kalian)/(nama repository github kalian)/blob/main/(path folder menyimpan screenshot output)/(nama file screenshot output).png)

contoh :
![Screenshot Output Unguided 1_1](https://github.com/DhimazHafizh/2311102151_Muhammad-Dhimas-Hafizh-Fathurrahman/blob/main/Pertemuan1_Modul1/Output-Unguided1-1.png)

##### Output 2
![Screenshot Output Unguided 1_2](https://github.com/(username github kalian)/(nama repository github kalian)/blob/main/(path folder menyimpan screenshot output)/(nama file screenshot output).png)

penjelasan unguided 1 

### 2. (isi dengan soal unguided 2)

```C++
source code unguided 2
```
### Output Unguided 2 :

##### Output 1
![Screenshot Output Unguided 2_1](https://github.com/(username github kalian)/(nama repository github kalian)/blob/main/(path folder menyimpan screenshot output)/(nama file screenshot output).png)

contoh :
![Screenshot Output Unguided 2_1](https://github.com/DhimazHafizh/2311102151_Muhammad-Dhimas-Hafizh-Fathurrahman/blob/main/Pertemuan1_Modul1/Output-Unguided2-1.png)

##### Output 2
![Screenshot Output Unguided 2_2](https://github.com/(username github kalian)/(nama repository github kalian)/blob/main/(path folder menyimpan screenshot output)/(nama file screenshot output).png)

penjelasan unguided 2

### 3. (isi dengan soal unguided 3)

```C++
source code unguided 3
```
### Output Unguided 3 :

##### Output 1
![Screenshot Output Unguided 3_1](https://github.com/(username github kalian)/(nama repository github kalian)/blob/main/(path folder menyimpan screenshot output)/(nama file screenshot output).png)

contoh :
![Screenshot Output Unguided 3_1](https://github.com/DhimazHafizh/2311102151_Muhammad-Dhimas-Hafizh-Fathurrahman/blob/main/Pertemuan1_Modul1/Output-Unguided3-1.png)

##### Output 2
![Screenshot Output Unguided 3_2](https://github.com/(username github kalian)/(nama repository github kalian)/blob/main/(path folder menyimpan screenshot output)/(nama file screenshot output).png)

penjelasan unguided 3

## Kesimpulan
...

## Referensi
[1] Triase. (2020). Diktat Edisi Revisi : STRUKTUR DATA. Medan: UNIVERSTAS ISLAM NEGERI SUMATERA UTARA MEDAN. 
<br>[2] Indahyati, Uce., Rahmawati Yunianita. (2020). "BUKU AJAR ALGORITMA DAN PEMROGRAMAN DALAM BAHASA C++". Sidoarjo: Umsida Press. Diakses pada 10 Maret 2024 melalui https://doi.org/10.21070/2020/978-623-6833-67-4.
<br>...
