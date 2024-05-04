## Bloques PCS 10GBASE

### Tabla de Contenidos
1. [Módulo completo](#módulo-completo)
   - [Parámetros](#parámetros)
   - [Inputs/Outputs](#inputsoutputs)
   - [Módulos internos](#módulos-internos)
2. [eth_phy_10g_rx](#eth_phy_10g_rx)
   - [Parámetros](#parámetros-1)
   - [Inputs/Outputs](#inputsoutputs-1)
   - [Módulos internos](#módulos-internos-1)
3. [xgmii_baser_dec_64](#xgmii_baser_dec_64)
   - [Parámetros](#parámetros-2)
   - [Inputs/Outputs](#inputsoutputs-2)
   - [Función](#función)
4. [eth_phy_10g_rx_if](#eth_phy_10g_rx_if)
   - [Parámetros](#parámetros-3)
   - [Inputs/Outputs](#inputsoutputs-3)
   - [Módulos internos](#módulos-internos-2)
   - [Función](#función-1)
5. [eth_phy_10g_rx_frame_sync](#eth_phy_10g_rx_frame_sync)
   - [Parámetros](#parámetros-4)
   - [Inputs/Outputs](#inputsoutputs-4)
   - [Función](#función-2)
6. [eth_phy_10g_rx_ber_mon](#eth_phy_10g_rx_ber_mon)
   - [Parámetros](#parámetros-5)
   - [Inputs/Outputs](#inputsoutputs-5)
   - [Función](#función-3)
7. [eth_phy_10g_rx_watchdog](#eth_phy_10g_rx_watchdog)
   - [Parámetros](#parámetros-6)
   - [Inputs/Outputs](#inputsoutputs-6)
   - [Función](#función-4)
8. [lfsr](#lfsr)
   - [Parámetros](#parámetros-7)
   - [Inputs/Outputs](#inputsoutputs-7)
   - [Función](#función-5)
9. [eth_phy_10g_tx](#eth_phy_10g_tx)
   - [Parámetros](#parámetros-8)
   - [Inputs/Outputs](#inputsoutputs-8)
   - [Módulos internos](#módulos-internos-3)
10. [xgmii_baser_enc_64](#xgmii_baser_enc_64)
    - [Parámetros](#parámetros-9)
    - [Inputs/Outputs](#inputsoutputs-9)
    - [Función](#función-6)
11. [eth_phy_10g_tx_if](#eth_phy_10g_tx_if)
    - [Parámetros](#parámetros-10)
    - [Inputs/Outputs](#inputsoutputs-10)
    - [Módulos internos](#módulos-internos-4)
    - [Función](#función-7)

### Módulo completo
<p align="center">
  <img width="1500" alt="modulo_completo_compuesto" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/97d15eee-0c2a-428d-9fd4-5cc2b7f59bd5">
</p>

## Parámetros
Corresponden al ancho de buses.
- data_width
- ctrl_width
- hdr_width

Controlan si se realiza una inversión de bits.
- bit_reverse

Controla si se deshabilita el scrambler.
- scrambler_disable

Habilita la generación y verificación de secuencias pseudoaleatorias.
- prbs31_enable

Controlan la profundidad del pipeline.
- tx_serdes_pipeline
- rx_serdes_pipeline

Controlan el desplazamiento de bits.
- bitslip_high_cycles
- bitslip_low_cycles

Contador de 125 microsegundos.
- count_125us

## Inputs/Outputs
Inputs
- tx_clk
- tx_rst
- rx_clk
- rx_rst
- xgmii_txd
- xgmii_txc
- cfg_tx_prbs31_enable
- cfg_rx_prbs31_enable
- serdes_rx_data
- serdes_rx_hdr

Outputs
- xgmii_rxd
- xgmii_rxc
- serdes_tx_data
- serdes_tx_hdr
- serdes_rx_bitslip
- serdes_rx_reset_req
- tx_bad_block
- rx_error_count
- rx_bad_block
- rx_sequence_error
- rx_block_lock
- rx_high_ber
- rx_status

#### Módulos internos
- [eth_phy_10g_rx](#eth_phy_10g_rx)
- [eth_phy_10g_tx](#eth_phy_10g_tx)

### eth_phy_10g_rx
<p align="center">
  <img width="1500" alt="rx_compuesto" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/ee91dc54-2fdf-44f4-83f7-fe71d4655521">
</p>

#### Parámetros
Corresponden al ancho de buses.
- data_width
- ctrl_width
- hdr_width

Controla si se realiza una inversión de bits.
- bit_reverse

Controla si se deshabilita el scrambler.
- scrambler_disable

Habilita la generación y verificación de secuencias pseudoaleatorias.
- prbs31_enable

Controlan la profundidad del pipeline.
- rx_serdes_pipeline

Controlan el desplazamiento de bits.
- bitslip_high_cycles
- bitslip_low_cycles

Contador de 125 microsegundos.
- count_125us

#### Inputs/Outputs
Inputs
- clk
- rst
- cfg_rx_prbs31_enable
- serdes_rx_data
- serdes_rx_hdr

Outputs
- xgmii_rxd
- xgmii_rxc
- serdes_rx_bitslip
- serdes_rx_reset_req
- rx_error_count
- rx_bad_block
- rx_sequence_error
- rx_block_lock
- rx_high_ber
- rx_status

#### Módulos internos
- [eth_phy_10g_rx_if](#eth_phy_10g_rx_if)
- [xgmii_baser_dec_64](#xgmii_baser_dec_64)


### xgmii_baser_dec_64
<p align="center">
  <img width="300" alt="xgmii_baser_enc_64" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/e4980c35-1351-49c4-950d-f7a389e53d71">
</p>

#### Parámetros
Corresponden al ancho de buses.
- data_width
- ctrl_width
- hdr_width

#### Inputs/Outputs
Inputs
- clk
- rst
- encoded_rx_data
- encoded_rx_hdr

Outputs
- xgmii_rxd
- xgmii_rxc
- rx_bad_block
- rx_sequence_error

#### Función
- Decodifica los datos y los convierte en datos XGMII estándar y señales de control.
- Detecta bloques incorrectos o mal formados con detección de errores.
- Maneja la sincronización de datos y control.

### eth_phy_10g_rx_if
<p align="center">
  <img width="1500" alt="rx_if_compuesto" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/7d7ab405-d085-43c5-9077-5280b86646f6">
</p>

#### Parámetros
- Corresponden al ancho de buses:
  - data_width
  - hdr_width

- Controla si se realiza una inversión de bits:
  - bit_reverse

- Controla si se deshabilita el scrambler:
  - scrambler_disable

- Habilita la generación y verificación de secuencias pseudoaleatorias:
  - prbs31_enable

- Controlan la profundidad del pipeline:
  - rx_serdes_pipeline

- Controlan el desplazamiento de bits:
  - bitslip_high_cycles
  - bitslip_low_cycles

- Contador de 125 microsegundos:
  - count_125us

#### Inputs/Outputs
Inputs
  - clk
  - rst
  - cfg_rx_prbs31_enable
  - serdes_rx_data
  - serdes_rx_hdr
  - rx_bad_block
  - rx_sequence_error

Outputs
  - encoded_rx_data
  - encoded_rx_hdr
  - serdes_rx_bitslip
  - serdes_rx_reset_req
  - rx_error_count
  - rx_block_lock
  - rx_high_ber
  - rx_status

#### Módulos internos
- [lfsr](#lfsr) (scrambler y prbs31)
- [eth_phy_10g_rx_frame_sync](#eth_phy_10g_rx_frame_sync)
- [eth_phy_10g_rx_ber_mon](#eth_phy_10g_rx_ber_mon)
- [eth_phy_10g_rx_watchdog](#eth_phy_10g_rx_watchdog)

#### Función
- Garantiza que los parámetros del ancho del bus sean correctos.
- Implementa un generador para manejar la inversión de bits y la profundidad del pipeline.
- Utiliza registros para almacenar el estado del scrambler, los datos descifrados, y el estado del PRBS.
- Implementa módulos de desencriptación, monitoreo de errores y control para garantizar la integridad de los datos.

### eth_phy_10g_rx_frame_sync
<p align="center">
  <img width="300" alt="rx_frame_sync" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/45f602c1-2202-4a7e-8431-6291298266c7">
</p>

#### Parámetros
Corresponden al ancho de buses.
- hdr_width

Controlan el desplazamiento de bits.
- bitslip_high_cycles
- bitslip_low_cycles

#### Inputs/Outputs
Inputs
- clk
- rst
- serdes_rx_hdr

Outputs
- serdes_rx_bitslip
- rx_block_lock

#### Función
Sincroniza y detecta bloques de datos en un enlace, controlando el bitslip según sea necesario.

### eth_phy_10g_rx_ber_mon
<p align="center">
  <img width="300" alt="rx_ber_mon" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/dc40c8e1-8c2e-493f-85c9-cbcaddd81037">
</p>

#### Parámetros
Corresponden al ancho de buses.
- hdr_width

Contador de 125 microsegundos.
- count_125us

#### Inputs/Outputs
Inputs
- clk
- rst
- serdes_rx_hdr

Outputs
- rx_high_ber

#### Función
- Monitorea la tasa de error de bit y activa una señal si esta es alta (supera un umbral previamente definido).

### eth_phy_10g_rx_watchdog
<p align="center">
  <img width="300" alt="rx_watchdog" src="https://github.com/sofiavalos/E

thernet_10g_PCS/assets/108819650/1133fe5c-cbeb-4630-be66-aceaef7fd39c">
</p>

#### Parámetros
Corresponden al ancho de buses.
- hdr_width

Contador de 125 microsegundos.
- count_125us

#### Inputs/Outputs
Inputs
- clk
- rst
- serdes_rx_hdr
- rx_bad_block
- rx_sequence_error
- rx_block_lock
- rx_high_ber

Outputs
- serdes_rx_reset_req
- rx_status

#### Función
- Determina el estado del receptor, errores de bloques y secuencia, y solicita reset en caso de ser necesario.

### lfsr
<p align="center">
  <img width="300" alt="lfsr" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/10eadbdb-cc1c-40bc-8380-e5596fa7cf46">
</p>

#### Parámetros
Corresponden al ancho de buses.
- lfsr_width
- data_with

Configura el LSFR.
- lfsr_poly
- lfsr_config
- lfsr_feed_forward

Realiza inversión de bits.
- reverse
- style

#### Inputs/Outputs
Inputs
- data_in
- state_in

Outputs
- data_out
- state_out

#### Función
- Dependiendo de su configuración, aplica scrambler, reverse y/o prbs31.

### eth_phy_10g_tx
<p align="center">
  <img width="1500" alt="tx_compuesto" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/620b4c69-f313-4bc4-81ea-aeff43cc64ba">
</p>

#### Parámetros
Corresponden al ancho de buses.
- data_width
- ctrl_width
- hdr_width

Controla si se realiza una inversión de bits.
- bit_reverse

Controla si se deshabilita el scrambler.
- scrambler_disable

Habilita la generación y verificación de secuencias pseudoaleatorias.
- prbs31_enable

Controlan la profundidad del pipeline.
- tx_serdes_pipeline

#### Inputs/Outputs
Inputs
- clk
- rst
- xgmii_txd
- xgmii_txc
- cfg_tx_prbs31_enable

Outputs
- serdes_tx_data
- serdes_tx_hdr
- tx_bad_block

#### Módulos internos
- [eth_phy_10g_tx_if](#eth_phy_10g_tx_if)
- [xgmii_baser_enc_64](#xgmii_baser_enc_64)

### xgmii_baser_enc_64
<p align="center">
  <img width="300" alt="xgmii_baser_enc_64" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/091ff344-cef2-4f74-a8e0-3b3e28d1655d">
</p>

#### Parámetros
Corresponden al ancho de buses.
- data_width
- ctrl_width
- hdr_width

#### Inputs/Outputs
Inputs
- clk
- rst
- xgmii_txd
- xgmii_txc

Outputs
- encoded_tx_data
- encoded_tx_hdr
- tx_bad_lock

#### Función
- Mapea los datos de XGMII a bloques específicos de 10G.
- Detecta bloques y señala bloques de transmisión inválidos.
- Utiliza registros para almacenar los datos codificados y los encabezados de salida.

### eth_phy_10g_tx_if
<p align="center">
  <img width="700" alt="tx_if_compuesto" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/1dc3c268-7af9-4728-8f6f-9afde50cea60">  
</p>

#### Parámetros
- Corresponden al ancho de buses:
  - data_width
  - hdr_width

- Controla si se realiza una inversión de bits:
  - bit_reverse

- Controla si se deshabilita el scrambler:
  - scrambler_disable

- Habilita la generación y verificación de secuencias pseudoaleatorias:
  - prbs31_enable

- Controlan la profundidad del pipeline:
  - tx_serdes_pipeline

#### Inputs/Outputs
Inputs
  - clk
  - rst
  - encoded_tx_data
  - encoded_tx_hdr
  - cfg_tx_prbs31_enable

Outputs
  - serdes_tx_data
  - serdes_tx_hdr

#### Módulos internos
- [lfsr](#lfsr) (scrambler y prbs31)

#### Función
- Declara reg y wires para el estado del mezclador de bits.
- Instancia un generador de secuencias que se actualiza en cada flanco positivo del reloj.
- Si prbs31_enable está activada y la señal de control correspondiente también, se utilizan los datos generados para la transmisión.
- El estado del mezclador se actualiza en cada flanco positivo del reloj y si la opción scrambler_disable está desactivada los datos codificados se mezclan antes de la transmisión.
- La salida puede ser opcionalmente invertida bit a bit dependiendo de la configuración de bit_reverse.
- Si serdes_pipeline es mayor que cero se crea un pipeline opcional.