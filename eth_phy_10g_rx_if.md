<p align="center">
  <img width="1500" alt="rx_if_compuesto" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/7d7ab405-d085-43c5-9077-5280b86646f6">
</p>

### Parámetros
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

### Inputs/Outputs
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

### Módulos internos
- lfsr (scrambler y prbs31)
- eth_phy_10g_rx_frame_sync
- eth_phy_10g_rx_ber_mon
- eth_phy_10g_rx_watchdog

### Función
- Garantiza que los parámetros del ancho del bus sean correctos.
- Implementa un generador para manejar la inversión de bits y la profundidad del pipeline.
- Utiliza registros para almacenar el estado del scrambler, los datos descifrados, y el estado del PRBS.
- Implementa módulos de desencriptación, monitoreo de errores y control para garantizar la integridad de los datos.