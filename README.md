# Lab4Web


---

# Langkah 1: Membuat Box Element
Buat file baru bernama **`lab4_box.html`**, lalu tambahkan kode berikut:

    ```html
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Box Element</title>
        <style>
            div {
                float:left;
                padding: 10px;  
            }
            .div1 {
                background: red;
            }
            .div2 {
                background: yellow;
            }
            .div3 {
                background: green;
            }
            .div4 {
                background: blue;
                clear: left;
                float: none;
            }
        </style>
    </head>
    <body>
        <header>
            <h1>Box Element</h1>
        </header>
        <section>
            <div class="div1">Div 1</div>
            <div class="div2">Div 2</div>
            <div class="div3">Div 3</div>
            <div class="div4">Div 4 (Clearfix)</div>
        </section>
    </body>
    </html>

<img width="960" height="600" alt="a" src="https://github.com/user-attachments/assets/9f6cccc5-79c4-4243-b454-18c0d75a765a" />


---

# Langkah 2: Membuat Layout Sederhana
Buat folder baru bernama lab4_layout, lalu di dalamnya buat file home.html dan style.css.

    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Layout Sederhana</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div id="container">
            <header>
                <h1>Layout Sederhana</h1>
            </header>
    
            <nav>
                <a href="home.html" class="active">Home</a>
                <a href="artikel.html">Artikel</a>
                <a href="about.html">About</a>
                <a href="kontak.html">Kontak</a>
            </nav>
    
            <section id="hero">
                <h1>Hello World!</h1>
                <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum lorem elit, 
                iaculis in nisl volutpat, malesuada tincidunt arcu.</p>
                <a href="#" class="btn btn-large">Learn more &raquo;</a>
            </section>
    
            <section id="wrapper">
                <section id="main">
                    <div class="row">
                        <div class="box">
                            <img src="https://dummyimage.com/120/db7d25/fff.png" alt="" class="image-circle">
                            <h3>Heading</h3>
                            <p>Donec sed odio dui. Etiam porta sem malesuada magna mollis euismod.</p>
                            <a href="#" class="btn btn-default">View detail</a>
                        </div>
                        <div class="box">
                            <img src="https://dummyimage.com/120/3e73e6/fff.png" alt="" class="image-circle">
                            <h3>Heading</h3>
                            <p>Donec sed odio dui. Etiam porta sem malesuada magna mollis euismod.</p>
                            <a href="#" class="btn btn-default">View detail</a>
                        </div>
                        <div class="box">
                            <img src="https://dummyimage.com/120/71e6d4/fff.png" alt="" class="image-circle">
                            <h3>Heading</h3>
                            <p>Donec sed odio dui. Etiam porta sem malesuada magna mollis euismod.</p>
                            <a href="#" class="btn btn-default">View detail</a>
                        </div>
                    </div>
    
                    <hr class="divider" />
                    <article class="entry">
                        <h2>First featurette heading.</h2>
                        <img src="https://dummyimage.com/150/7b8a70/fff.png" alt="">
                        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                    </article>
    
                    <hr class="divider" />
                    <article class="entry">
                        <h2>Second featurette heading.</h2>
                        <img src="https://dummyimage.com/150/7b8a70/fff.png" alt="" class="right-img">
                        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
                    </article>
                </section>
    
                <aside id="sidebar">
                    <div class="widget-box">
                        <h3 class="title">Widget Header</h3>
                        <ul>
                            <li><a href="#">Widget Link</a></li>
                            <li><a href="#">Widget Link</a></li>
                            <li><a href="#">Widget Link</a></li>
                        </ul>
                    </div>
                    <div class="widget-box">
                        <h3 class="title">Widget Text</h3>
                        <p>Vestibulum lorem elit, iaculis in nisl volutpat, malesuada tincidunt arcu.</p>
                    </div>
                </aside>
            </section>
    
            <footer>
                <p>&copy; 2021 - Universitas Pelita Bangsa</p>
            </footer>
        </div>
    </body>
    </html>

## Kode CSS Style

    /* import google font */ 
    @import url('https://fonts.googleapis.com/css2?family=Open+Sans:ital,wght@0,300;0,400;0,600;0,700;0,800;1,300;1,400;1,600;1,700;1,800&display=swap'); 
    @import url('https://fonts.googleapis.com/css2?family=Open+Sans+Condensed:ital,wght@0,300;0,700;1,300&display=swap'); 
    
    /* Reset CSS */ 
    * { 
        margin: 0; 
        padding: 0; 
    } 
    
    body { 
        line-height:1; 
        font-size:100%; 
        font-family:'Open Sans', sans-serif; 
        color:#5a5a5a; 
    } 
    
    #container { 
        width: 980px; 
        margin: 0 auto; 
        box-shadow: 0 0 1em #cccccc; 
    } 
    
    /* header */ 
    header { 
        padding: 20px; 
    } 
    
    header h1 { 
        margin: 20px 10px; 
        color: #b5b5b5; 
    } 
    
    /* navigasi */ 
    nav { 
        display: block; 
        background-color: #1f5faa; 
    } 
    
    nav a { 
        padding: 15px 30px; 
        display: inline-block; 
        color: #ffffff; 
        font-size: 14px; 
        text-decoration: none; 
        font-weight: bold; 
    } 
    
    nav a.active, 
    nav a:hover { 
        background-color: #2b83ea; 
    } 
    
    /* Hero Panel */ 
    #hero { 
        background-color: #e4e4e5; 
        padding: 50px 20px; 
        margin-bottom: 20px; 
    } 
    
    #hero h1 { 
        margin-bottom: 20px; 
        font-size: 35px; 
    } 
    
    #hero p { 
        margin-bottom: 20px; 
        font-size: 18px; 
        line-height: 25px; 
    } 
    
    /* main content */ 
    #wrapper { 
        margin: 0; 
    } 
    
    #main { 
        float: left; 
        width: 640px; 
        padding: 20px; 
    } 
    
    /* sidebar area */ 
    #sidebar { 
        float: left; 
        width: 260px; 
        padding: 20px; 
    } 
    
    /* widget */ 
    .widget-box { 
        border:1px solid #eee; 
        margin-bottom:20px; 
    } 
    
    .widget-box  .title { 
        padding:10px 16px; 
        background-color:#428bca; 
        color:#fff; 
    } 
    
    .widget-box ul { 
        list-style-type:none; 
    } 
    
    .widget-box li { 
        border-bottom:1px solid #eee; 
    } 
    
    .widget-box li a { 
        padding:10px 16px; 
        color:#333; 
        display:block; 
        text-decoration:none; 
    } 
    
    .widget-box li:hover a { 
        background-color:#eee; 
    } 
    
    .widget-box p { 
        padding:15px; 
        line-height:25px; 
    } 
    
    /* footer */ 
    footer { 
        clear:both; 
        background-color:#1d1d1d; 
        padding:20px; 
        color:#eee; 
    } 
    
    /* box */ 
    .box { 
        display:block; 
        float:left; 
        width:33.333333%; 
        box-sizing:border-box; 
        -moz-box-sizing:border-box; 
        -webkit-box-sizing:border-box; 
        padding:0 10px; 
        text-align:center; 
    } 
    
    .box h3 { 
        margin: 15px 0; 
    } 
    
    .box p { 
        line-height: 20px; 
        font-size: 14px; 
        margin-bottom: 15px; 
    } 
    
    box img { 
        border: 0; 
        vertical-align: middle; 
    } 
    
    .image-circle { 
        border-radius: 50%; 
    } 
    
    .row { 
        margin: 0 -10px; 
        box-sizing: border-box; 
        -moz-box-sizing: border-box; 
        -webkit-box-sizing: border-box; 
    } 
    
    .row:after, .row:before, 
    .entry:after, .entry:before { 
        content:''; 
        display:table; 
    } 
    
    .row:after, 
    .entry:after { 
        clear:both; 
    } 
    
    .divider { 
        border:0; 
        border-top:1px solid #eeeeee; 
        margin:40px 0; 
    } 
    
    /* entry */ 
    .entry { 
        margin: 15px 0; 
    } 
    
    .entry h2 { 
        margin-bottom: 20px; 
    } 
    
    .entry p { 
        line-height: 25px; 
    } 
    
    .entry img { 
        float: left; 
        border-radius: 5px; 
        margin-right: 15px; 
    } 
    
    .entry .right-img { 
        float: right; 
    }

### Halaman Home
<img width="960" height="600" alt="home1" src="https://github.com/user-attachments/assets/668a46a4-14db-43e0-84fd-ff2f5da56cf6" />
<img width="959" height="299" alt="home2" src="https://github.com/user-attachments/assets/f32d434e-f321-4abf-84a9-b96c20c5a6e2" />

#### Halaman Artikel
<img width="960" height="600" alt="artikel" src="https://github.com/user-attachments/assets/5d6069aa-d808-4496-ab5e-e93c02feb67a" />



---


# Langkah #: Menambahkan Layout About
Tambahkan file about.html di folder lab4_layout berisi layout deskripsi dan portfolio sederhana.

    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Tentang Kami</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div id="container">
            <header>
                <h1>Tentang Kami</h1>
            </header>
    
            <nav>
                <a href="home.html">Home</a>
                <a href="about.html" class="active">About</a>
                <a href="artikel.html">Artikel</a>
                <a href="kontak.html">Kontak</a>
            </nav>
    
            <section id="main">
                <h2>Deskripsi</h2>
                <p>Website ini dibuat sebagai latihan dasar layout menggunakan HTML5 dan CSS Float.</p>
    
                <h2>Portfolio</h2>
                <ul>
                    <li>Project 1 - Desain Web</li>
                    <li>Project 2 - Sistem Informasi Penjualan</li>
                    <li>Project 3 - Aplikasi kalkulator</li>
                </ul>
            </section>
    
            <footer>
                <p>&copy; 2025 - Universitas Pelita Bangsa</p>
            </footer>
        </div>
    </body>
    </html>
    
<img width="960" height="600" alt="about" src="https://github.com/user-attachments/assets/36266712-3d5b-47f9-a397-bb31bb9988df" />
> Tampilan halaman About berisi teks deskripsi diri dan daftar portfolio.




---

# Langkah 4: Menambahkan Layout Kontak
Tambahkan file kontak.html di folder lab4_layout berisi form isian nama, email, dan pesan.

    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Kontak Kami</title>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <div id="container">
            <header>
                <h1>Kontak Kami</h1>
            </header>
    
            <nav>
                <a href="home.html">Home</a>
                <a href="artikel.html">Artikel</a>
                <a href="about.html">About</a>
                <a href="kontak.html" class="active">Kontak</a>
            </nav>
    
            <section id="main">
                <h2>Hubungi Kami</h2>
                <form>
                    <label>Nama:</label><br>
                    <input type="text" name="nama" placeholder="Masukkan nama"><br><br>
    
                    <label>Email:</label><br>
                    <input type="email" name="email" placeholder="Masukkan email"><br><br>
    
                    <label>Pesan:</label><br>
                    <textarea name="pesan" rows="5" placeholder="Tulis pesan Anda..."></textarea><br><br>
    
                    <button type="submit">Kirim</button>
                </form>
            </section>
    
            <footer>
                <p>&copy; 2025 - Universitas Pelita Bangsa</p>
            </footer>
        </div>
    </body>
    </html>
    
<img width="960" height="600" alt="kontak" src="https://github.com/user-attachments/assets/556d6020-6eed-4ec5-b3d8-461781ea7387" />
> Tampilan halaman Contact menampilkan form sederhana dan informasi kontak di sidebar.




---


# Hasil Akhir

Tampilan akhir menunjukkan web layout sederhana dengan:

Header

Navigasi

Hero panel

Main content

Sidebar

Footer
Serta halaman tambahan untuk About dan Kontak.



---

🖋️ Selesai — Praktikum 4: CSS Layout

---
