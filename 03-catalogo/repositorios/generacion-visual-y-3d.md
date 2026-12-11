# Generación audiovisual y 3D

Fichas de herramientas locales de generación de video, animación de retratos y modelos 3D. Ninguna está instalada.

## Wan2GP / WanGP

- [Repositorio](https://github.com/deepbeepmeep/Wan2GP): interfaz local que reúne modelos y flujos de generación de imágenes, video y audio; el soporte de modelos cambia con las versiones.
- **GPU/dependencias:** no asumir que todos los modelos funcionan con 6 GB de VRAM. El README ofrece combinaciones diferentes de Python, PyTorch y CUDA (por ejemplo, Python 3.10.9/PyTorch 2.7.1/CUDA 12.8 y Python 3.11.14/PyTorch 2.10/CUDA 13), según GPU. Revisar la guía del modelo elegido.
- **Instalación/estado:** recomienda entorno aislado; tiene opción de instalación con Pinokio. No instalar sin conocer GPU, espacio en disco y versiones de controladores. No instalado.

## LivePortrait

- [Repositorio enviado](https://github.com/KwaiVGI/LivePortrait) redirige actualmente al repositorio [KlingAIResearch/LivePortrait](https://github.com/KlingAIResearch/LivePortrait).
- **Uso:** implementación PyTorch para animar retratos a partir de imágenes y video guía; también incluye modalidad para animales.
- **Requisitos/estado:** README documenta entorno Conda/Python y pesos preentrenados. El código declara MIT; revisar por separado los términos de los pesos/modelos y los derechos/consentimiento de imagen y video. No instalado.

## Hunyuan3D-2

- [Repositorio](https://github.com/Tencent-Hunyuan/Hunyuan3D-2): genera formas 3D condicionadas por imagen y texturas para mallas, en etapas separadas.
- **VRAM indicada por el README:** 6 GB para generación de forma; 16 GB para generación de forma y textura. Son cifras del proyecto para configuraciones/modelos admitidos, no garantía para cualquier GPU.
- **Plataformas/dependencias:** documenta uso en Windows, macOS y Linux, con PyTorch y dependencias CUDA/rasterizador. El código, los pesos y el servicio oficial pueden tener condiciones distintas; revisarlas antes de uso comercial.
- **Estado:** no instalado; requiere modelos grandes y entorno GPU dedicado.

## Relacionado

- [Catálogo de repositorios](../repositorios.md)
- [Modo trabajo/Office](../../01-modos/trabajo-office.md)
