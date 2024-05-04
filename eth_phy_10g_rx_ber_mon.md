<p align="center">
  <img width="300" alt="rx_ber_mon" src="https://github.com/sofiavalos/Ethernet_10g_PCS/assets/108819650/dc40c8e1-8c2e-493f-85c9-cbcaddd81037">
</p>

### Parámetros
Corresponden al ancho de buses.
- hdr_width

Contador de 125 microsegundos.
- count_125us

### Inputs/Outputs
Inputs
- clk
- rst
- serdes_rx_hdr

Outputs
- rx_high_ber

### Función
- Monitorea la tasa de error de bit y activa una señal si esta es alta (supera un umbral previamente definido).