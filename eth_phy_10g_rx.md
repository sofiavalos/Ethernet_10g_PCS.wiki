<p align="center">
  <img width="1500" alt="rx_compuesto" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/ee91dc54-2fdf-44f4-83f7-fe71d4655521">
</p>

### Parámetros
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

### Inputs/Outputs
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

### Módulos internos
- [eth_phy_10g_rx_if](#eth_phy_10g_rx_if)
- [xgmii_baser_dec_64](#xgmii_baser_dec_64)