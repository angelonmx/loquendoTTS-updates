# loquendoTTS-updates

Repositorio publico **solo de actualizaciones** de [loquendoTTS](https://github.com/angelonmx/loquendoTTS).

Aqui no hay codigo fuente. Solo dos cosas:

- `updates/full.json`: el manifiesto que lee la app para saber si hay version nueva (version, notas de
  los cambios y, por arquitectura, el enlace al APK y su SHA-256).
- Las **releases** con los APK ya firmados.

Los APK se compilan y se firman en el repositorio privado y se publican aqui automaticamente al
etiquetar una version. La app comprueba antes de instalar que el paquete y la version coinciden con el
manifiesto, que el SHA-256 es el mismo y que el certificado de firma es el de la app instalada.

El motor Loquendo, sus complementos y las bases de voz son propiedad de Nuance Communications.
