## Módulo completo
<p align="center">
  <img width="1500" alt="modulo_completo_compuesto" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/97d15eee-0c2a-428d-9fd4-5cc2b7f59bd5">
</p>

### Parámetros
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

### Inputs/Outputs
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


### Módulos internos
- [eth_phy_10g_rx](https://github.com/sofiavalos/Ethernet_10g_PCS/wiki/eth_phy_10g_rx)
- eth_phy_10g_tx