# Daftar Menyesuaikan jQuery Flexslider
Di bawah ini adalah semua pilihan yang tersedia untuk menyesuaikan FlexSlider sesuai dengan kebutuhan Anda, bersama dengan nilai standar. Untuk contoh tentang cara menggunakan properti ini untuk pembuatan canggih
```text
namespace: "flex-",             //{BARU} String: Prefix string yang melekat pada kelas setiap elemen yang dihasilkan oleh plugin
selector: ".slides &gt; li",       //{BARU} Selector: Harus cocok dengan pola sederhana. '{container} & gt; {slide} '- Abaikan pola di risiko Anda sendiri
animation: "fade",              //String: Pilih jenis animasi Anda, "fade" atau "slide"
easing: "swing",               //{BARU} String: Menentukan metode pelonggaran digunakan dalam transisi jQuery. jQuery mengurangi Plugin didukung!
direction: "horizontal",        //String: Pilih arah geser, "horizontal" atau "vertical"
reverse: false,                 //{BARU} Boolean: Reverse arah animasi
animationLoop: true,             //Boolean: Haruskah loop animasi? Jika salah, directionNav akan menerima "menonaktifkan" kelas di kedua ujung
smoothHeight: false,            //{BARU} Boolean: Biarkan ketinggian slider untuk menghidupkan lancar dalam mode horisontal  
startAt: 0,                     //Integer: The slide yang slider harus memulai. notasi array (0 = pertama geser)
slideshow: true,                //Boolean: Animate slider otomatis
slideshowSpeed: 7000,           //Integer: Mengatur kecepatan slideshow bersepeda, dalam milidetik
animationSpeed: 600,            //Integer: Mengatur kecepatan animasi, dalam milidetik
initDelay: 0,                   //{BARU} Integer: Mengatur penundaan inisialisasi, dalam milidetik
randomize: false,               //Boolean: Mengacak urutan slide

// fitur kegunaan
pauseOnAction: true,            //Boolean: Jeda slideshow ketika berinteraksi dengan elemen kontrol, sangat dianjurkan.
pauseOnHover: false,            //Boolean: Jeda slideshow ketika melayang di atas slider, kemudian melanjutkan ketika tidak lagi melayang
useCSS: true,                   //{BARU} Boolean: Slider akan menggunakan transisi CSS3 jika tersedia
touch: true,                    //{BARU} Boolean: Memungkinkan navigasi swipe sentuhan slider pada perangkat sentuh diaktifkan
video: false,                   //{BARU} Boolean: Jika menggunakan video dalam slider, akan mencegah CSS3 3D Transforms untuk menghindari gangguan grafis

// Kontrol utama
controlNav: true,               //Boolean: Buat navigasi untuk kontrol paging dari setiap slide? Catatan: Tinggalkan berlaku untuk penggunaan Kontrol panduan
directionNav: true,             //Boolean: Buat menu untuk navigasi sebelumnya / berikutnya? (true/false)
prevText: "Previous",           //String: Mengatur teks untuk "sebelumnya" item directionNav
nextText: "Next",               //String: Mengatur teks untuk "berikutnya" item directionNav

// Navigasi sekunder
keyboard: true,                 //Boolean: Memungkinkan slider navigasi melalui keyboard kiri / kanan tombol
multipleKeyboard: false,        //{BARU} Boolean: Memungkinkan navigasi keyboard untuk mempengaruhi beberapa slider. perilaku default memotong navigasi keyboard dengan lebih dari satu slider ini.
mousewheel: false,              //{DIPERBARUI} Boolean: Membutuhkan jquery.mousewheel.js (https://github.com/brandonaaron/jquery-mousewheel) - Memungkinkan slider navigasi melalui roda mouse
pausePlay: false,               //Boolean: Buat jeda / bermain unsur dinamis
pauseText: 'Pause',             //String: Mengatur teks untuk "pause" jeda Putar barang
playText: 'Play',               //String: Mengatur teks untuk "bermain" pause Putar barang

// Spesial khusus
controlsContainer: "",          //{DIPERBARUI} Selector: PENGGUNAAN CLASS SELECTOR. Menyatakan yang wadah elemen navigasi harus ditambahkan juga. kontainer default adalah elemen FlexSlider. Contoh penggunaan akan ".flexslider-container". Properti diabaikan jika diberikan elemen tidak ditemukan.
manualControls: "",             //Selector: Menyatakan navigasi kontrol kustom. Contoh akan ".flex-control-nav li" atau "#tab-nav li img", dll jumlah elemen dalam controlNav Anda harus sesuai dengan jumlah slide / tab.
sync: "",                       //{BARU} Selector: Cermin tindakan yang dilakukan pada slider ini dengan slider yang lain. Gunakan dengan hati-hati.
asNavFor: "",                   //{BARU} Selector: properti internal terkena untuk mengubah slider ke navigasi thumbnail untuk slider lain

// Pilihan Carousel
itemWidth: 0,                   //{BARU} Integer: lebar kotak-model item carousel individu, termasuk perbatasan horisontal dan padding.
itemMargin: 0,                  //{BARU} Integer: Margin antara item korsel.
minItems: 0,                    //{BARU} Integer: jumlah minimum item carousel yang harus terlihat. Produk yang akan mengubah ukuran mulus ketika di bawah ini.
maxItems: 0,                    //{BARU} Integer: Jumlah maksimum item carousel yang harus terlihat. Produk yang akan mengubah ukuran mulus ketika di atas batas ini.
move: 0,                        //{BARU} Integer: Jumlah item carousel yang harus bergerak pada animasi. Jika 0, slider akan memindahkan semua item terlihat.
                                
// Callback API
start: function(){},            //Callback: function(slider) - Kebakaran saat slider beban slide pertama
before: function(){},           //Callback: function(slider) - Kebakaran asynchronously dengan masing-masing animasi slider
after: function(){},            //Callback: function(slider) - Kebakaran setelah setiap animasi slider selesai
end: function(){},              //Callback: function(slider) - Kebakaran saat slider mencapai slide terakhir (asynchronous)
added: function(){},            //{BARU} Callback: function(slider) - Kebakaran setelah slide ditambahkan
removed: function(){} //{BARU} Callback: function(slider) - Kebakaran setelah slide dihapus
```