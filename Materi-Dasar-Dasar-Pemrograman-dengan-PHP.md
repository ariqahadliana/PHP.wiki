Tugas : Silahkan dipelajari, untuk praktikumnya kerjakan Latihan 1 dan 2 di Modul 4

***
**Latihan 1**

* Pada Latihan 1 hal pertama yang kita buat adalah membuat form input HTML yang mana kode HTML seperti berikut ini : 

 <html>
 <body>
 <form action="output1br.php" method="post">
 NIM: <input type="text" name="nim"><br>
 Nama: <input type="text" name="nama"><br>
 Jenis Kelamin : <BR>
 <input type=RADIO name="kelamin" value="L"> Laki-laki 
 <input type=RADIO name="kelamin" value="P"> Perempuan <BR>
 Program Studi :
 <SELECT NAME="prodi" >
 <OPTION VALUE="Sisitem informasi">SISTEM INFORMASI
 <OPTION VALUE="Fisika">FISIKA
 <OPTION VALUE="Biologi">BIOLOGI
 <OPTION VALUE="Matematikla">MATEMATIKA
 <input type="submit">
 </form>
 </body>
 </html> 


Tampilan koding data awal

<img width="432" alt="FROM" src="https://user-images.githubusercontent.com/62318676/84340135-2de5cd80-abca-11ea-91f3-2a33bf2e33f8.PNG">

<form action="output1br.php" method="post"> 

Output 

<img width="336" alt="output from" src="https://user-images.githubusercontent.com/62318676/84341229-cbda9780-abcc-11ea-8a9a-22ab04c8565e.PNG">

**Penjelasan :** 

from action => merujuk pada file tabel output 

method => merujuk pada penamaan alias pada file output

* Kemudian kita akan membuat penanganan input di PHP, PHP dapat menangani variabel input melalui dua macam environment variabel yaitu $_GET dan $_POST. Kali ini kita akan menggunakan variabel $_POST, kode PHP-nya sebagai berikut : 

<html>
<body>

	<table border="1" cellpadding="1">
  	<tr>
    <td>NIM</td>
    <td><?php echo $_POST["nim"]; ?></td>
    </tr>
    <tr>
    <td>Nama</td>
    <td><?php echo $_POST["nama"]; ?></td>
    </tr>
    <tr>
    <td>Jenis Kelamin</td>
    <td><?php echo $_POST["kelamin"]; ?></td>
    </tr>
    <tr>
    <td>Program Studi</td>
    <td><?php echo $_POST["prodi"]; ?></td>
</table>
</center>
</body></html>


Tampilan Coding 

<img width="366" alt="codingoutput1" src="https://user-images.githubusercontent.com/62318676/84341618-c29dfa80-abcd-11ea-87de-d6c3fcc5dc5e.PNG">


Output

<img width="508" alt="ouputcoding1" src="https://user-images.githubusercontent.com/62318676/84341639-ce89bc80-abcd-11ea-933f-49c9be0e4e4c.PNG">



**Penjelasan echo $_POST["nim"] :**
$_POST berfungsi untuk memanggil data yang telah diinputkan agar bisa ditampilkan di file action.  Pemanggilan Method GET Menggunakan $_GET. Fungsinya sama dengan $_POST, yaitu membuat data agar bisa ditampilkan dalam file action (file tujuan).


* Kemudian jika kedua file tersebut selesai kita simpan dengan ekstensi file HTML dan PHP. Pertama menuju ke htdocs (C:\xampp\htdocs) lokasinya akan berbeda tergantung tempat instalisasi XAMPP. Setelah itu buat folder dengan nama from.php dan output1br dan simpan file tersebut difolder tersebut.

<img width="615" alt="file" src="https://user-images.githubusercontent.com/62318676/84342394-a307d180-abcf-11ea-9eec-522ac7bee5e6.PNG">

***

**OUTPUT NO 1**
* Sebelum di Submit

<img width="328" alt="ot1" src="https://user-images.githubusercontent.com/62318676/84342552-098cef80-abd0-11ea-877a-39de48d2d431.PNG">

* Sesudah di Submit

<img width="345" alt="ot1sesuda" src="https://user-images.githubusercontent.com/62318676/84342553-0abe1c80-abd0-11ea-883f-93a31ece1e0b.PNG">

***

**Latihan 2**

* Pada Latihan 1 hal pertama yang kita buat adalah membuat form input HTML yang mana kode HTML seperti berikut ini : 

<html>
 <body> 
<form action="output2.php" method="POST"> 
 	NIM : <INPUT TYPE=TEXT NAME="nim"> <BR> <BR> 
 	Nama : <INPUT TYPE=TEXT NAME="nama"> <BR> <BR> 
 	Jenis Kelamin : <BR> 
 	<INPUT TYPE=RADIO NAME="kelamin" VALUE="L"> Laki-laki <BR>
 	<INPUT TYPE=RADIO NAME="kelamin" VALUE="P"> Perempuan <BR> 
	Alamat : <BR> 
	<TEXTAREA NAME="ALAMAT" ROWS=2 COLS=50> </TEXTAREA> <BR>
	Program Studi : 
	<SELECT NAME="prodi" > 
		<OPTION VALUE="FIS">FISIKA 
			<OPTION VALUE="BIO">BIOLOGI 
				<OPTION VALUE="MAT">MATEMATIKA 
					<OPTION VALUE="SI">SISTEM INFORMASI 
					</SELECT> 
					<BR> Bahasa Pemrograman yang dikuasai : <BR>
					 <INPUT TYPE=CHECKBOX NAME="cek[]" VALUE="PASCAL/DELPHI"> PASCAL/DELPHI <BR> 
					 <INPUT TYPE=CHECKBOX NAME="cek[]" VALUE="C/C++"> C/C++" <BR> 
					 <INPUT TYPE=CHECKBOX NAME="cek[]" VALUE="Visual Basic"> Visual Basic <BR> 
 
</FORM>  
</body>  
</html

Tampilan koding :


<img width="711" alt="2" src="https://user-images.githubusercontent.com/62318676/84342828-bff0d480-abd0-11ea-99a2-09774fa9eb4b.PNG">

Tampilan output : 

<img width="359" alt="2mhs" src="https://user-images.githubusercontent.com/62318676/84342915-f890ae00-abd0-11ea-8955-5d742bd001f4.PNG">

**Penjelasan :** 

from action => merujuk pada file tabel output 

method => merujuk pada penamaan alias pada file output

* Kemudian kita akan membuat penanganan input di PHP, PHP dapat menangani variabel input melalui dua macam environment variabel yaitu $_GET dan $_POST. Kali ini kita akan menggunakan variabel $_POST, kode PHP-nya sebagai berikut : 

<html>
<body>

	    <table border="1" cellpadding="1">
  	<tr>
     <td>NIM</td>
    <td><?php echo $_POST["nim"]; ?></td>
    </tr>
    <tr>
    <td>Nama</td>
    <td><?php echo $_POST["nama"]; ?></td>
    </tr>
    <tr>
    <td>Jenis Kelamin</td>
    <td><?php echo $_POST["kelamin"]; ?></td>
    </tr>
    <td>Alamat</td>
    <td><?php echo $_POST["ALAMAT"]; ?></td>
    </tr>
    <tr>
    <td>Bahasa Pemograman yang di sukai</td>
    <td><?php if (isset( $_POST['cek'])) {
        $cek=$_POST['cek'];
        echo "";
        for ($i=0; $i < count($cek) ; $i++){
            echo $cek[$i]."<br>";
        }
    }
?></td>
</tr>
</table>
</center>
</body>
</html>

Tampilan koding :

<img width="380" alt="2ou" src="https://user-images.githubusercontent.com/62318676/84343174-a734ee80-abd1-11ea-8ed8-f1564ec4a1b1.PNG">

Tampilan output :

<img width="359" alt="2mhs" src="https://user-images.githubusercontent.com/62318676/84343172-a603c180-abd1-11ea-8c62-7fa970e14702.PNG">


**Penjelasan echo $_POST["nim"]; :**
$_POST berfungsi untuk memanggil data yang telah diinputkan agar bisa ditampilkan di file action.  Pemanggilan Method GET Menggunakan $_GET. Fungsinya sama dengan $_POST, yaitu membuat data agar bisa ditampilkan dalam file action (file tujuan).


* Kemudian jika kedua file tersebut selesai kita simpan dengan ekstensi file HTML dan PHP. Pertama menuju ke htdocs (C:\xampp\htdocs) lokasinya akan berbeda tergantung tempat instalisasi XAMPP. Setelah itu buat folder dengan nama mhs.php dan output2 dan simpan file tersebut difolder tersebut.

<img width="557" alt="save2" src="https://user-images.githubusercontent.com/62318676/84343343-1d395580-abd2-11ea-9d15-8f43d7076c1b.PNG">


***

**OUTPUT NO 2**

Sebelum di Submit:

<img width="345" alt="2AKHIR" src="https://user-images.githubusercontent.com/62318676/84343460-743f2a80-abd2-11ea-9fda-5bf2fcf71614.PNG">

Sesudah di Submit : 

<img width="332" alt="2AKHRRRBR" src="https://user-images.githubusercontent.com/62318676/84344274-8752fa00-abd4-11ea-9383-9fd013dcb13d.PNG">