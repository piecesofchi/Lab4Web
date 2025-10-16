# Lab4Web


---

## Langkah 1: Membuat Box Element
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

## Langkah 2: Membuat Layout Sederhana
Buat folder baru bernama lab4_layout, lalu di dalamnya buat file home.html dan style.css.


## Langkah 2: Membuat Layout Sederhana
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
