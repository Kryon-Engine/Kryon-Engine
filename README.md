# Nova Engine (Kryon)

Motor de videojuegos y entorno de desarrollo modular escrito en **Rust**, impulsado por **Vulkan** a través de `wgpu` y gestión de ventanas multiplataforma mediante `winit`.

---

## Arquitectura del Proyecto

El repositorio está organizado como un **Cargo Workspace** dividido en cuatro módulos principales para separar el núcleo del motor de las herramientas de compilación, edición y pruebas:

```text
Nova-Engine/
├── Cargo.toml          # Configuración central del Cargo Workspace y dependencias compartidas
├── Kryon-Api/          # Librería principal del motor (gestión de ventanas, renderizado Vulkan/wgpu, core)
├── Kryon-Compiler/     # Compilador de assets, shaders y empaquetado de proyectos
├── Kryon-Editor/       # Interfaz visual y entorno de desarrollo de escenas
└── Kryon-Testing/      # Sandbox y entorno de pruebas visuales para validar módulos del motor
```

### Descripción de los Crates

* **`kryon-api` (Librería):** El corazón del motor. Encapsula el ciclo de vida de la aplicación, la creación de ventanas (`winit`) y el pipeline gráfico (`wgpu` sobre backend Vulkan).
* **`kryon-compiler` (Binario / Librería):** Herramienta encargada de procesar recursos, compilar escenas y preparar builds finales.
* **`kryon-editor` (Binario):** Aplicación de escritorio para construir niveles, inspeccionar entidades y gestionar proyectos creados con el motor.
* **`kryon-testing` (Binario):** Ejecutable dedicado a pruebas de integración visuales y experimentación rápida con las APIs de `kryon-api`.

---

## Requisitos Previos

* **Rust & Cargo** (Edición 2021 o superior): [Instalar Rust](https://rust-lang.org)
* **Drivers gráficos con soporte para Vulkan** actualizados (NVIDIA, AMD o Intel).
* *(Opcional)* **Vulkan SDK** instalado en el sistema para capas de validación y depuración gráfica.

---

## Instalación y Uso

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com
   cd Nova-Engine
   ```

2. **Verificar que todo el workspace compila:**
   ```bash
   cargo check --workspace
   ```

3. **Ejecutar cada módulo desde la raíz del proyecto:**

   * **Lanzar el entorno de pruebas (`Kryon-Testing`):**
     ```bash
     cargo run -p kryon-testing
     ```
   * **Lanzar el editor (`Kryon-Editor`):**
     ```bash
     cargo run -p kryon-editor
     ```
   * **Ejecutar el compilador (`Kryon-Compiler`):**
     ```bash
     cargo run -p kryon-compiler
     ```

---

## Tecnologías Utilizadas

* **[Rust](https://rust-lang.org)** — Lenguaje principal del motor.
* **[winit](https://github.com/rust-windowing/winit)** — Gestión de ventanas y bucle de eventos.
* **[wgpu](https://github.com/gfx-rs/wgpu)** — Abstracción gráfica moderna configurada con backend **Vulkan**.
* **[pollster](https://github.com/zesterer/pollster)** — Ejecución síncrona ligera para inicialización de dispositivos GPU.

---

## Roadmap

- [x] Estructura modular con Cargo Workspace (`Api`, `Compiler`, `Editor`, `Testing`)
- [x] Creación de ventanas con `winit 0.30`
- [x] Inicialización de superficie y dispositivo `wgpu` forzado a Vulkan
- [ ] Pipeline de renderizado básico y shaders en WGSL
- [ ] Sistema de entrada (teclado y ratón) y control de tiempo (`DeltaTime`)
- [ ] Integración de UI en `Kryon-Editor`
- [ ] Sistema de escenas y componentes (ECS)

---

## Licencia

Este proyecto está bajo la licencia **MIT** — consulta el archivo `LICENSE` para más detalles.
