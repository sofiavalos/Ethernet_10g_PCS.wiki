<p align="center">
  <img width="300" alt="rx_frame_sync" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/45f602c1-2202-4a7e-8431-6291298266c7">
</p>

### Parámetros
Corresponden al ancho de buses.
- hdr_width

Controlan el desplazamiento de bits.
- bitslip_high_cycles
- bitslip_low_cycles

### Inputs/Outputs
Inputs
- clk
- rst
- serdes_rx_hdr

Outputs
- serdes_rx_bitslip
- rx_block_lock

### Función
Sincroniza y detecta bloques de datos en un enlace, controlando el bitslip según sea necesario.
