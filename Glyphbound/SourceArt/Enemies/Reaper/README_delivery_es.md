# FinalBoss: bitácora y entrega ASSETS → CENTRAL

## Autoría de los dibujos base
La persona confirma expresamente que **los dos dibujos base, vista frontal y vista posterior, fueron hechos a mano por Angélica Leon**, participante del equipo. Acreditar a Angélica Leon como autora de ambos dibujos iniciales y distinguirlos de las iteraciones posteriores asistidas por IA en Tripo. El nombre de cuenta del canvas no sustituye este crédito.

## Canvas inspeccionado directamente
https://studio.tripo3d.ai/es/canvas/share/01a1d8dc-ca3e-7cf5-b0d1-3d812d9308d3
Proyecto mostrado: `Sin título`; cuenta mostrada: `romelt766358`; sección `Draft to Assets`.

Se observaron 12 nodos:
- Dos dibujos subidos: `Subir` (vista posterior del personaje encapuchado, con espalda/columna expuesta) y `Subir (1)` (vista frontal con túnica y arma/bastón largo).
- Seis iteraciones de imagen: `Generar imagen` y `Generar imagen (1)` a `Generar imagen (5)`.
- Cuatro resultados 3D: `Malla de topología inteligente`, `Smart UV`, `Generación de texturas` y `PBR`.

Desarrollo visual observado: las dos filas parten de los dibujos sobre papel y muestran interpretaciones posteriores del personaje con capucha/túnica oscura. La fila posterior conserva el detalle de espalda expuesta; la frontal desarrolla la figura con un arma/bastón ornamental de tonos verdes. Los resultados de texturizado y PBR muestran el personaje oscuro con detalles verdes en el arma.
No se observan nodos de rigging ni animación. La vista compartida no expuso aristas en el árbol de accesibilidad: la disposición espacial no certifica cada dependencia. No estaban disponibles prompts literales, modelos/versiones, parámetros, costes, IDs de tareas ni fechas originales. No se realizaron generaciones ni modificaciones al canvas.

## Auditoría estructural del GLB
Original: `C:\Users\Romelt\Pictures\FinalBoss.glb`.
Método: JSON GLB leído con PowerShell/.NET y Get-FileHash -Algorithm SHA256.
- 23.043.692 bytes.
- Una malla; primitivas TRIANGLES (mode 4).
- 37.545 vértices contabilizados por accessors POSITION, no necesariamente posiciones únicas.
- 53.627 triángulos por recuento de índices.
- Un material y tres imágenes embebidas.
- Sin skins/esqueleto y sin clips de animación.

No se inspeccionó visualmente el GLB ni se validó en Unreal. Una sola malla no determina si cuerpo, ropa y arma son componentes geométricos separables. La relación con el canvas se registra por el contexto proporcionado, sin correspondencia de ID de exportación verificada.

## Entrega y trabajo pendiente para CENTRAL
Se entrega FinalBoss.glb original sin modificar. Incorporar a la trazabilidad el crédito de Angélica Leon por ambos dibujos base. Importar y comprobar escala, orientación, materiales, geometría, colisiones y coste de renderizado. Preparar rig y animaciones para uso como jefe móvil según el diseño del juego; el archivo recibido no los contiene. Revisar separación/agarre del arma y deformación de túnica/cuerpo si se necesitan. Comprobar emisión verde en Unreal, sin asumir que el aspecto de las imágenes ya constituye un efecto funcional.
No se considera validado en juego. La autoría manual de las referencias está confirmada por la persona; condiciones de uso/licencia del procesamiento y otros aspectos de derechos no se han auditado. Sin preguntas bloqueantes para recibir e inspeccionar el asset.

Registro/inspección: 2026-11-14, hora de Caracas; no acredita fecha original de generación.
Carpeta CENTRAL: \\192.168.31.188\Incoming\ASSETS\20261114-170911_FinalBoss
SHA-256 FinalBoss.glb: 162C3669CCDA75E01B9BEE89BCE43EA4DF7CCA126C3E6B34451ACED614123468
Copia verificada: coincide con el original.

## Reemplazo vigente: versión con rig
Por instrucción de la persona, se reemplazó el archivo entregado `FinalBoss.glb` por el contenido de `C:\Users\Romelt\Pictures\FinalBossRigged.glb`. El nombre de destino se conserva para sustituir la entrega anterior; su contenido ahora es la versión con rig. Los originales locales no se modificaron.

Auditoría del reemplazo mediante JSON GLB:
- 23.975.188 bytes; una malla, 37.545 vértices por accessor POSITION y 53.627 triángulos.
- Un skin de **80 articulaciones**, un nodo con skin asignado y atributos JOINTS_0/WEIGHTS_0 presentes.
- Un material, tres imágenes y **cero clips de animación**.
- SHA-256 vigente: 5AC94C12C6A1A57E88A764494797AEE42526E9226732C1B69F07E0744E935BF9. Destino verificado contra el original.

Esta sección sustituye el estado anterior de «sin esqueleto» y el pendiente de generar rig. Sigue pendiente validar pesos/deformaciones y preparar animaciones e integración en Unreal. La igualdad de recuentos no demuestra identidad geométrica exacta. El crédito de Angélica Leon por los dibujos frontal y posterior permanece vigente. No se reinspeccionó el canvas para este reemplazo.
