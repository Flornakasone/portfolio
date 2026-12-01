# Portfolio de Florencia Nakasone

Mi portfolio personal como QA Engineer. Reúne mi experiencia en Core Banking, las áreas de negocio que conozco y mis proyectos de testing.

![Vista previa del portfolio](og.jpg)

**Sitio:** https://flornakasone.github.io/portfolio/

## Qué muestra

- **Experiencia:** QA en Core Banking (Naranja X), con foco en retenciones impositivas y conciliación contable sobre Mambu.
- **Skills:** separadas entre lo que uso a diario en el trabajo y lo que estoy aprendiendo en el curso y en proyectos propios.
- **Proyectos:** [minimoda-test](https://github.com/Flornakasone/minimoda-test) y [job-finder-bot-template](https://github.com/Flornakasone/job-finder-bot-template), cada uno con lo que encontré al probarlos.
- **Contacto:** formulario que llega a mi mail.

## Cómo está hecho

Es un único archivo, `index.html`, con el CSS y el JavaScript adentro. No usa frameworks ni dependencias de pago. Lo único externo es la tipografía Manrope, que se carga desde Google Fonts.

- Español e inglés, con botón para cambiar de idioma. El idioma elegido queda guardado en el navegador.
- Modo claro y oscuro. Respeta la preferencia del sistema y se puede cambiar a mano.
- Diseño pensado primero para celular.
- Accesibilidad: enlace para saltar al contenido, foco visible, etiquetas en los formularios y animaciones desactivadas si el sistema lo pide (`prefers-reduced-motion`).
- Formulario de contacto con [Web3Forms](https://web3forms.com). Si no hay clave configurada, abre el programa de correo con el mensaje armado.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | El sitio completo |
| `foto.jpg` | Foto del inicio |
| `og.jpg` | Imagen de vista previa al compartir el link (1200x630) |
| `Florencia_Nakasone_CV.pdf` | CV descargable |

## Probarlo en tu compu

Abrí `index.html` en el navegador. No hace falta instalar nada.

## Configurar el formulario

1. Pedí una clave gratis en [web3forms.com](https://web3forms.com) con tu mail.
2. En `index.html`, buscá `var WEB3FORMS_KEY = '';` y pegá la clave entre las comillas.

La clave de Web3Forms está pensada para estar en el código del sitio, no es un dato secreto.

## Publicarlo

El sitio se publica con GitHub Pages desde la rama `gh-pages`:

```
git add .
git commit -m "Actualización del portfolio"
git push origin master:gh-pages
```

Los cambios tardan uno o dos minutos en verse.

## Contacto

- LinkedIn: https://www.linkedin.com/in/flornakasone/
- Mail: flornakasone@gmail.com
