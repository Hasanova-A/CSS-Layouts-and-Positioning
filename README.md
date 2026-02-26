# CSS Layouts & Positioning 🏗️

Salam! Bu repository də veb səhifələrin strukturunu və elementlərin ekranda necə yerləşdiyini dərindən anlamaq üçün etdiyim praktiki layihələrdən ibarətdir. Əgər əvvəlki mərhələlərdə rənglər və mətnlərlə işləyirdimsə, burada əsas hədəfim bütöv və mürəkkəb səhifə karkasları (layouts) qurmaq olub.

## 🛠 Nələri öyrəndim və tətbiq etdim?

- **Mövqeləndirmə (CSS Positioning):** Elementlərin ekranda azad şəkildə hərəkət etdirilməsi üçün `position: relative` və `position: absolute` xüsusiyyətlərindən istifadə edərək bir elementin digərinə nəzərən mövqeyini təyin etməyi öyrəndim.
- **Float və Clear məntiqi:** Şəkillərin və ya fərqli məlumat qutularının sağa/sola yaslanması üçün `float: left` və `float: right` tətbiq etdim. Onlardan sonra gələn elementlərin düzülüşünün pozulmaması üçün isə `clear: both` xüsusiyyətindən istifadə etdim.
- **Müasir Düzülüş - Flexbox:** `classic-website-layout.html` və `flex-and-float-grid.html` layihələrində elementləri daha səliqəli və responsiv yan-yana düzmək üçün `display: flex` və `display: inline-flex` kimi müasir CSS üsullarını yoxladım, aralarındakı məsafə üçün `gap` istifadə etdim.
- **Ölçüləndirmə (Responsive Units):** Sabit piksel (px) ölçülərindən qaçaraq, ekran ölçüsünə görə dəyişən `%` (faiz) və `vh` (viewport height) ölçü vahidlərini aktiv tətbiq etdim.
- **Semantik Layout:** Header, naviqasiya menyusu (`<nav>`), əsas məzmun, yan panel (sidebar) və footer hissələrindən ibarət olan klassik, real bir veb-sayt şablonunu sıfırdan qurdum.

## 📂 Layihədəki Faylların Xülasəsi
- `business-page-layout.html` - "Nick's Beef Jerky" üçün yığılmış, float və inline-block xüsusiyyətlərinin sınaqdan keçirildiyi sadə biznes səhifəsi eskizi.
- `absolute-relative-layout.html` - Rəngli qutuların iç-içə keçdiyi və `absolute`/`relative` pozisiyalarının fərqini öyrənmək üçün hazırlanmış vizual test səhifəsi.
- `flex-and-float-grid.html` - Səhifəni sağ və sol olmaqla iki böyük sütuna bölərək, onların içərisində mürəkkəb grid/qutu strukturu yaratdığım layihə.
- `classic-website-layout.html` - Real layihələrdə ən çox istifadə edilən klassik veb-sayt (Header, Navbar, Content, Sidebar, Footer) quruluşunun CSS ilə tam şəkildə yığılması.

