# Certifications section (removed 2026-12-16, to be built later)

Removed from the live site on request. To restore it:

1. Paste the HTML into `index.html` between the TECHNICAL ARSENAL section and the TOOLKIT section.
2. Paste the CSS into `styles.css` just before `/* ---------- TOOLKIT ---------- */`.
3. Add `--certs: #0b2850;` back to the `:root` colour list in `styles.css`.
4. Add `.cert-list li` back to the reveal selector in the script at the bottom of `index.html`
   (the line starting `document.querySelectorAll('.reveal, .service-list li, .project, ...`).
5. On phones, add inside the `@media (max-width: 480px)` block:
   `.cert-list li { flex-direction: column; align-items: flex-start; }`
6. Put certificate images in `images/cert-1.png` ... `cert-4.png` and replace the names/issuers.

The "Certifications" chip group inside Technical Arsenal is still on the page.

## HTML

```html
  <!-- ============ CERTIFICATIONS ============ -->
  <section id="certifications" class="certs">
    <div class="narrow">
      <h2 class="section-title">Certifications</h2>
      <ul class="cert-list">
        <li>
          <div class="cert-img"><img src="images/cert-1.png" alt="Certificate 1" onerror="this.parentNode.classList.add('ph')" /></div>
          <p>&bull; Certificate Name 1 | Issuer</p>
        </li>
        <li>
          <div class="cert-img"><img src="images/cert-2.png" alt="Certificate 2" onerror="this.parentNode.classList.add('ph')" /></div>
          <p>&bull; Certificate Name 2 | Issuer</p>
        </li>
        <li>
          <div class="cert-img"><img src="images/cert-3.png" alt="Certificate 3" onerror="this.parentNode.classList.add('ph')" /></div>
          <p>&bull; Certificate Name 3 | Issuer</p>
        </li>
        <li>
          <div class="cert-img"><img src="images/cert-4.png" alt="Certificate 4" onerror="this.parentNode.classList.add('ph')" /></div>
          <p>&bull; Certificate Name 4 | Issuer</p>
        </li>
      </ul>
    </div>
  </section>
```

## CSS

```css
/* ---------- CERTIFICATIONS ---------- */
.certs { background: var(--certs); padding: 54px 0 48px; }
.cert-list { border: 1px solid var(--line); background: rgba(255,255,255,.035); }
.cert-list li {
  display: flex; align-items: center; gap: 11px;
  padding: 11px 13px; border-bottom: 1px solid var(--line);
}
.cert-list li:last-child { border-bottom: 0; }
.cert-img {
  flex: 0 0 140px; height: 106px; border-radius: 6px; overflow: hidden;
  background: #fff; border: 4px solid #fff; box-shadow: 0 2px 8px rgba(0,0,0,.35);
  position: relative;
}
.cert-img img { width: 100%; height: 100%; object-fit: cover; display: block; }
.cert-img.ph::after { inset: 0; content: "Certificate"; font-size: 9px; }
.cert-img.ph img { height: 100%; }
.cert-list p { font-size: 10.5px; line-height: 1.6; color: #fff; }
```
