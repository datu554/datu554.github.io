# Mala Vida — dossier breu del projecte

## Context i objectiu

Mala Vida és una discoteca fictícia de reggaetón i música comercial. El lloc informa sobre sessions, experiències VIP i vies de contacte. S'adreça a persones interessades en sortir de nit i a grups que volen consultar una reserva.

## Navegació

- `index.html`: portada d'entrada amb vídeo i accés al web.
- `principal.html`: presentació, esdeveniments, entrades i serveis, VIP, sobre nosaltres i contacte.
- `prive.html`: política de privadesa, galetes i avís legal.
- `CSS/`: un full d'estils extern per pàgina.

## Planificació

1. Definir el públic, els continguts i les seccions.
2. Dibuixar el prototip de portada i pàgina principal (`prototipo.svg`).
3. Implementar l'HTML semàntic, la navegació i els estils responsive.
4. Afegir formulari, pàgina legal, metadades i dades estructurades bàsiques.
5. Validar HTML i CSS, comprovar recursos i enllaços, publicar i gravar el vídeo.

## Decisions tècniques

Els `title` i `meta description` expliquen el contingut de cada pàgina. `viewport` permet el disseny mòbil i les metadades Open Graph milloren la descripció quan es comparteix l'enllaç. Les imatges tenen text alternatiu, els camps del formulari tenen `label` associada i la navegació usa enllaços interns. La portada incorpora JSON-LD `WebSite`; la pàgina principal, `WebPage` amb `NightClub` i una `ItemList` que coincideix amb les tres sessions visibles; la pàgina legal, `WebPage`. No es fan servir dades `Event` sense dates verificades. El formulari utilitza `mailto:` i necessita una aplicació de correu configurada; un formulari web real requereix un servei o servidor.

## Pendent abans del lliurament

- Copiar les carpetes originals `img/` i `video/` al costat dels HTML. Verificar que tots els noms coincideixen, inclòs `fondo.mp4.mp4`.
- Completar la identitat i els terminis de conservació a `prive.html`. Confirmar que `info@malavida.es` és una adreça operativa. Revisar galetes si s'afegeixen serveis externs.
- Substituir els enllaços genèrics a les pàgines d'inici d'Instagram, TikTok i Facebook pels perfils reals, si existeixen.
- Validar cadascun dels tres HTML a https://validator.w3.org/nu/ i cada CSS a https://jigsaw.w3.org/css-validator/ . Guardar evidències i corregir avisos.
- Comprovar visualment en ordinador i mòbil, publicar en un allotjament, lliurar l'URL i gravar el vídeo individual de 5–8 minuts mostrant el web i el codi.

## Guió suggerit per al vídeo

Presenta el projecte i les pàgines; ensenya el prototip; obre `principal.html` i explica `header`, `main`, `section`, `article`, `footer`, formulari i CSS responsive; mostra `title`, descripció i JSON-LD; ensenya les validacions del W3C; explica privadesa i galetes; acaba amb dificultats i aprenentatges propis.
