<p align="center">
  <img width="300" alt="xgmii_baser_enc_64" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/e4980c35-1351-49c4-950d-f7a389e53d71">
</p>

### Parámetros
Corresponden al ancho de buses.
- data_width
- ctrl_width
- hdr_width

### Inputs/Outputs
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

### Función
- Decodifica los datos y los convierte en datos XGMII estándar y señales de control.
- Detecta bloques incorrectos o mal formados con detección de errores.
- Maneja la sincronización de datos y control.