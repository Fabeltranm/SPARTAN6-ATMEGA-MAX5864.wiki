# Configuración Framework para FPGA
## Herramientas de Sintetización

* [instalación ISE](https://www.xilinx.com/getlicense)
* [Vivado](https://www.xilinx.com/products/design-tools/vivado.html)
* [yosys](http://www.clifford.at/yosys/)
* [migen](https://github.com/Fabeltranm/lm32_SoC/wiki/Instalación-y-configuración-de-las-herramientas-Litex-y-migen)


## Instalar el IDE de su preferencia
* [Vim](https://www.vim.org/)
* [Atom](https://atom.io/)
* [Eclipse](https://www.eclipse.org) + [PyDev](https://www.pydev.org/)
* [Sublime Text](http://www.sublimetext.com)

Esta guía, se basa en el editor Atom, y por lo tanto se recomienda instalar los siguientes paquetes en este IDE:

`apm install language-verilog`

## Instalación de ISEWebpack
## Instalar driver programación para FPGA

Dependiendo de la tecnología FPGA y/o la tarjeta de desarrollo a usar, se debe instalar y configurar las  herramienta de inicialización, porgramación y borrado de FPGA (Ej. Digilent Adept , xc3sprog). Seguir las instrucciones de instalación de cada proveedor:

* [Digilent Adept](https://reference.digilentinc.com/reference/software/adept/start?redirect=1#software_downloads). En linux instalar Runtime y Utilities
* [xc3sprog](http://xc3sprog.sourceforge.net/)
* [openOCD](http://openocd.org/getting-openocd/)

´openOCD´, ademas de programar el firmware y ser una herramienta para el Debug en el chip, es útil para descargar el bitstream a la FPGA o a la Flash.
Se recomienda tener la última versión actualizada  de openOCD, para ello descargar el código fuente del link: [https://sourceforge.net/p/openocd/code/ci/master/tree/](https://sourceforge.net/p/openocd/code/ci/master/tree/).  para cargar el bitstream, a la FPGA debe ejecutar el siguiente comando  
'''
 openocd -f quacho_basic_at.cfg -c "init;xc6s_print_dna xc6s.tap;shutdown"

'''

