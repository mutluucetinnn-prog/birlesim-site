
Birlesim Mühendislik - Hazır Statik Web Sitesi
=============================================

İçerik:
- index.html
- styles.css
- assets/logo.png
- assets/hero.png

Özellikler:
- Modern, koyu tonlu kurumsal tasarım
- Menü: Ana Sayfa, Hakkımızda, Hizmetlerimiz, Projeler, Bize Ulaşın
- İletişim formu Formspree örneği ile yapılandırıldı (action alanı örnek). 
  Formun doğrudan **mutlu.cetinn@hotmail.com** adresine gitmesi için iki seçenek:

1) Formspree kullan (kolay, ücretsiz plan mevcut)
   - https://formspree.io/ adresine gidin, ücretsiz hesap açın.
   - Yeni bir form endpoint oluşturun ve action URL'sini README'de örneklenen URL ile değiştirin.
   - Formspree ayarlarında e-posta bildirimlerinizi sağlayın.

2) Netlify Forms (Netlify ile deploy ederken kullanılabilir)
   - Netlify'e deploy ederken formu `netlify`'ye uygun şekilde düzenleyin (data-netlify="true").
   - Netlify panelinden form gönderimlerini görebilir ve e-posta bildirimleri ayarlayabilirsiniz.

Hızlı Deploy (Vercel):
- Vercel'e (https://vercel.com) giriş yapın.
- "New Project" -> "Import" -> "Upload" seçeneği ile ZIP dosyasını yükleyin veya GitHub repo'su oluşturup Vercel'e bağlayın.
- Deploy tamamlandığında size bir *.vercel.app adresi verilir.

Notlar:
- Logo ve hero görseller placeholder olarak eklendi. Gerçek proje görselleriyle değiştirin.
- Tasarım React değil; statik HTML/CSS olduğu için GitHub Pages, Netlify veya Vercel gibi servislerde kolayca yayınlanır.

İletişim:
- Hazırlayan: ChatGPT (site taslağı)
