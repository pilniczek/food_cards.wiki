## Design

Hi-fi design není cílem. Appka vychází z defaultu MUI. Je zbytečné pálit čas designem, když se chceme soustředit primárně na backend/fullstack/login.

## PWA

Appka má být schopna fungovat i bez napojení na BE s predefined setem dat plus tím, co uživatel do appky zadá.

## Login

Přihlášení pouze přes 3rd party service. Žádná možnost jméno/heslo.

Anonymní používání jen tak, že se klientova data ukládají v zařízení, nikam na server.

Co budeme dělat, když anonymní user bude chtít přejít do modu s přihlášením? Zatím nevíme.

## Backend/Database/CMS

CMS správa defaultních receptů.

Backend supabase.

---

## Pseudo-user stories

### První offline použití cestou na nákup

Uživatel otevře web. Chce appku používat bez účtu. Chce co nejrychleji vygenerovat seznam receptů na týden dopředu a prohlédnout si nákupní seznam.

### První online použití před cestou na nákup

Uživatel otevře web. Chce appku používat přes google účet. Chce co nejrychleji vygenerovat seznam receptů na týden dopředu a prohlédnout si nákupní seznam.

### První online použití zkoumavého živatele

Uživatel otevře web. Chce appku používat přes google účet. Chce si nejdřív prohlédnout seznam predefinovaných receptů. Některé vymaže a jeden si přidá. Vygeneruje seznam receptů na týden dopředu, prohlédne si nákupní seznam a vyháže ty položky, které doma má.

### První online použití “když večer nemám co dělat”

Uživatel otevře web. Hodí si ho na plochu. Pustí. Chce appku používat přes google účet. Nechce zkoumat predefinované recepty, nenahraje si je. Zadá si pár vlastních pokrmů. Vygeneruje seznam receptů na týden dopředu, prohlédne si nákupní seznam a vyháže ty položky, které doma má.