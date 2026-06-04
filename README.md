# Nomer-Antrian<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Antrian SPMB SMP Negeri 1 Pagerbarang</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:linear-gradient(135deg,#0f4c81,#1f75d8);
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    padding:20px;
}

.container{
    background:white;
    width:100%;
    max-width:600px;
    border-radius:20px;
    padding:30px;
    box-shadow:0 10px 30px rgba(0,0,0,.2);
}

h1{
    text-align:center;
    color:#0f4c81;
    margin-bottom:10px;
}

.sub{
    text-align:center;
    margin-bottom:25px;
    color:#666;
}

.input-group{
    margin-bottom:15px;
}

label{
    display:block;
    margin-bottom:5px;
    font-weight:600;
}

input{
    width:100%;
    padding:12px;
    border:1px solid #ccc;
    border-radius:10px;
}

button{
    width:100%;
    padding:14px;
    border:none;
    border-radius:10px;
    background:#0f4c81;
    color:white;
    font-size:16px;
    cursor:pointer;
    font-weight:bold;
}

button:hover{
    background:#0c3d67;
}

.ticket{
    display:none;
    margin-top:25px;
    padding:25px;
    border-radius:15px;
    text-align:center;
    background:#f2f8ff;
    border:2px dashed #0f4c81;
}

.nomor{
    font-size:60px;
    font-weight:bold;
    color:#0f4c81;
}

.info{
    margin-top:10px;
    text-align:left;
}

.info p{
    margin:5px 0;
}

.footer{
    text-align:center;
    margin-top:15px;
    color:#666;
    font-size:14px;
}
</style>
</head>

<body>

<div class="container">
    <h1>ANTRIAN SPMB</h1>
    <div class="sub">
        SMP Negeri 1 Pagerbarang<br>
        Tahun Pelajaran 2026/2027
    </div>

    <form id="antrianForm">
        <div class="input-group">
            <label>Nama Lengkap</label>
            <input type="text" id="nama" required>
        </div>

        <div class="input-group">
            <label>NISN</label>
            <input type="text" id="nisn" required>
        </div>

        <div class="input-group">
            <label>Asal Sekolah</label>
            <input type="text" id="asal" required>
        </div>

        <button type="submit">
            Ambil Nomor Antrian
        </button>
    </form>

    <div class="ticket" id="ticket">
        <h2>Nomor Antrian Anda</h2>

        <div class="nomor" id="nomorAntrian">
            A-001
        </div>

        <div class="info">
            <p><b>Nama :</b> <span id="tNama"></span></p>
            <p><b>NISN :</b> <span id="tNisn"></span></p>
            <p><b>Asal Sekolah :</b> <span id="tAsal"></span></p>
        </div>

        <div class="footer">
            Tunjukkan nomor antrian ini kepada Panitia SPMB
        </div>
    </div>
</div>

<script>

if(!localStorage.getItem("nomorAntrian")){
    localStorage.setItem("nomorAntrian",0);
}

document.getElementById("antrianForm")
.addEventListener("submit",function(e){

    e.preventDefault();

    let nama=document.getElementById("nama").value;
    let nisn=document.getElementById("nisn").value;
    let asal=document.getElementById("asal").value;

    let nomor=parseInt(localStorage.getItem("nomorAntrian"))+1;

    localStorage.setItem("nomorAntrian",nomor);

    let formatNomor="A-"+String(nomor).padStart(3,'0');

    document.getElementById("nomorAntrian").innerText=formatNomor;
    document.getElementById("tNama").innerText=nama;
    document.getElementById("tNisn").innerText=nisn;
    document.getElementById("tAsal").innerText=asal;

    document.getElementById("ticket").style.display="block";

    const data={
        nomor:formatNomor,
        nama:nama,
        nisn:nisn,
        asal:asal,
        waktu:new Date().toLocaleString()
    };

    let daftar=JSON.parse(localStorage.getItem("daftarAntrian")) || [];
    daftar.push(data);
    localStorage.setItem("daftarAntrian",JSON.stringify(daftar));

});

</script>

</body>
</html>
