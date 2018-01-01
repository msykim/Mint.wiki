Linux’da Rar Şifresi Nasıl Kırılır?

Bir Linux (Mint) kullanıcısı olarak değinmesem olmazdı tabiki, Linux’da da oldukça kolay bir şekilde şifreli dosyanızı kırmanızı sağlayan bir araç mevcut.

Linux’da Kullanacağımız araç Rarcrack, öncelikle uygulamayı kurmak için aşağıdaki kodu uçbirime yazarak kullanacağımız aracı kuralım.

apt-get install rarcrack

Uygulamayı kurduktan sonra şifremizi kıracağımız dosyanın bulunduğu yerde uçbirimi çalıştıralım. Ben masaüstünde kendi oluşturduğum bir dosyada denedim. Bunun için masaüstüne sağ tıklayıp burada uçbirimi aç demeniz yeterlidir.

Şifresini kıracağım dosya .rar formatında ve ismi ise asd.rar, bu nedenle aşağıdaki kodu uçbirime yazarak şifreyi kırması için komut veriyorum.

rarcrack –type rar asd.rar

Sizde kıracağınız dosyanın bulunduğu yerde uçbirimi çalıştırıp “rarcrack –type (şifresini kıracağınız dosyanın formatı) (şifresini kıracağınız dosyanın adını formatıda dahil olarak) yazarak şifreyi kırabilirsiniz.

Tabi ben kolay bir şifre ile test ederek yaptım şifrenizin zorluğuna göre bu işlem günler bile sürebilir. 

[msy](www.msy.kim)