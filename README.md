# Trivasoft 3D free travel

Trivasoft **Interactive 3D Real Estate Experience** məhsulu üçün təqdimat saytı. Auditoriya: MTK və developer şirkətləri.

Canlı demo: https://demo2.trivasoft.az/

## Struktur

```
index.html   — bütün səhifə (HTML, CSS, JS bir faylda)
img/         — demo layihədən ekran görüntüləri
```

Build tələb olunmur — `index.html` faylını istənilən statik hostinqdə (GitHub Pages, Netlify, öz serveriniz) yerləşdirmək kifayətdir.

## Əlaqə formu

Form hələ backend-ə qoşulmayıb və bu halda istifadəçiyə müraciətin **göndərilmədiyini** açıq bildirir.
Qoşmaq üçün `index.html`-də formun `data-endpoint` atributuna JSON `POST` qəbul edən ünvan yazın:

```html
<form id="lead" ... data-endpoint="https://example.com/api/lead">
```

Göndərilən sahələr: `name`, `company`, `phone`, `email`, `project`.
