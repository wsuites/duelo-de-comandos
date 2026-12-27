# Duelo de Comandos

Juego de disparos 2D visto desde arriba, por equipos (Rojo contra Azul), hecho en un solo archivo HTML.

- **Modos:** Bomba, Captura la bandera y Duelo por equipos.
- **5 mapas:** Desierto, Puerto, Ruinas, Ciudad y Fortaleza, con túneles, azoteas, agua y tirolinas.
- **4 agentes** con dos habilidades y una ulti cada uno, tienda con dinero, granadas y bots.
- **En línea entre amigos** (peer-to-peer con [PeerJS](https://peerjs.com/)), o solo contra bots.

## Cómo jugar en línea

1. Abre la página, escribe tu nombre y toca **Crear sala en línea**.
2. Pásale el código de 4 letras a tus amigos. Ellos abren la misma página, escriben el código y tocan **Unirme**.
3. El anfitrión elige modo, mapa y tamaño de equipo y toca **Empezar partida**. Los puestos vacíos se llenan con bots.

El anfitrión simula la partida y los demás le envían sus controles. Se necesita internet para que PeerJS conecte a los jugadores; algunas redes muy cerradas pueden bloquear la conexión.

## Controles

| Tecla | Acción |
|---|---|
| WASD | Moverte |
| Ratón / clic | Apuntar / disparar |
| 1 2 3 4, rueda | Arma principal, pistola, cuchillo, granadas |
| Q, E | Habilidades |
| X | Ulti |
| F | Tomar arma del piso / devolver granada |
| G | Soltar arma |
| B | Tienda (en tu zona de salida o en la fase de compra) |
| Z | Órdenes a tus bots |
| Tab | Tabla de puntos |
