<img src="assets/icons/mainLogo.png" alt="TIF Virtual Mouse" width="100"/>

# Visionic

Sistema de reconocimiento de gestos manuales que transforma movimientos naturales de la mano en un control preciso del ratón. Desarrollado con técnicas modernas de visión por computadora y aprendizaje automático, Visionic ofrece una forma intuitiva y accesible de interactuar con la computadora.

## Características

- 🖱️ Reconocimiento preciso de mano y gestos para controlar el ratón
- 🎵 Retroalimentación sonora configurable para los gestos
- 📷 Compatibilidad con cámaras web externas e integradas
- 🛑 Visualización de la cámara en tiempo real
- 🛠️ Configuración personalizable a través de una interfaz gráfica sencilla
  
## Comenzar

> [!NOTE]
> Asegurarse de tener instalado en su ordenador Git y Python 3.12.8

1. Clona el repositorio:
```bash
git clone https://github.com/MartinMosqueira/TIFVirtualMouse.git
cd TIFVirtualMouse
```

2. Crea y activa un entorno virtual:
```bash
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
```

3. Instala dependencias:
```bash
pip install -r requirements.txt
```

4. Ejecutar la aplicación:
```bash
python main.py
```

## Configuración

La aplicación se puede configurar desde la interfaz gráfica:
- Activar o desactivar la retroalimentación sonora
- Cambiar entre la cámara externa y la integrada
- Activar o desactivar la visualización de la cámara

## Licencia

Este proyecto se distribuye bajo la licencia LNC-PE. Consulta el archivo LICENSE para obtener más información.
