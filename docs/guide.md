# ARA 2625 — Mountaineer · Rain: Detailed Usage Guide

## English

### Purpose
ARA 2625 is a local-first, trilingual (EN/PT/ES) earth & climate agent page. As the Mountaineer, it helps you read rain as a mountain variable: how precipitation changes trail grip, stream crossings, rockfall risk, visibility, bivouac choice, and turnaround timing. It is a planning companion, not a substitute for official forecasts, park guidance, or your own judgement in the field.

### Quick start
1. Open `index.html` directly in a browser, or visit the GitHub Pages deployment. No account, server, or build step is required.
2. Choose English, Português, or Español. Every label, prompt, and result should keep parity across the three languages.
3. Describe your route: summit or pass, altitude band, aspect, trail surface, river crossings, shelter options, and the time window you can move in.
4. Add the rain picture you already have: expected onset, intensity, duration, freezing level, wind, and any recent rainfall that may have saturated the ground.
5. Review the agent's reading, then convert it into concrete decisions: start earlier, shorten the route, carry poles, add a dry layer, or postpone.

### How the Mountaineer reads rain
- **Onset vs. exposure:** rain that begins before a ridge or exposed traverse matters more than the same rain on a forested descent.
- **Intensity and surface:** drizzle on granite slabs, wet limestone, mud, and scree each change footing differently; name the surface so the advice stays specific.
- **Accumulation:** 5 mm in an hour, 20 mm over a day, and three wet days in a row are different problems — the last mainly threatens streams, saturated slopes, and campsite drainage.
- **Freezing level:** rain near 0 °C can become verglas, wet snow, or ice on shaded rock; state your highest altitude.
- **Wind-driven rain:** horizontal rain defeats hoods and shell zips, accelerates cooling, and cuts visibility for navigation.
- **Streams:** mountain streams can rise within an hour of heavy rain upstream, even under a clear sky at the crossing.

### Inputs that improve the answer
- Route name, distance, elevation gain, and the crux section.
- Start time, latest safe turnaround time, and daylight remaining.
- Group size, experience, clothing system, and whether anyone is already cold or tired.
- Escape routes, huts, roadheads, and mobile coverage.
- Recent conditions: snowline, saturated trails, fallen trees, or swollen crossings.

### Outputs to expect
A structured reading of rain risk for the route, a go / shorten / postpone recommendation with reasons, gear adjustments (shell, insulation, poles, headlamp, dry bags), crossing and campsite cautions, and a checklist for the morning of departure. If information is missing, the agent should ask rather than invent a forecast.

### Safety rules
- Never let a page overrule thunder, rising water, or a partner who is shivering uncontrollably.
- Turn around on time, not on hope: agree the turnaround hour before leaving.
- Keep one complete dry layer sealed for emergencies, and protect phone, map, and headlamp from water.
- Tell someone your route and expected return, especially when rain may erase tracks and cairn visibility.

### Local-first and privacy
The page runs in your browser. Notes you type stay on your device unless you choose to share them. There is no account and no tracking requirement to use the agent.

### Troubleshooting
- **Blank page:** open `index.html` from the repository root and confirm JavaScript is enabled.
- **A language looks incomplete:** compare EN/PT/ES strings and report the missing key; parity is a project rule.
- **Tests:** run `node tests/run.mjs` to verify the page structure, translations, and required files.

---

## Português

### Finalidade
O ARA 2625 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES). Como Montanhista, ele ajuda a ler a chuva como variável de montanha: como a precipitação altera aderência da trilha, travessias de riachos, risco de queda de pedras, visibilidade, escolha do bivaque e horário de retorno. É um companheiro de planejamento, não substitui previsões oficiais, orientações do parque nem seu julgamento em campo.

### Início rápido
1. Abra `index.html` no navegador ou acesse o GitHub Pages. Não exige conta, servidor nem build.
2. Escolha English, Português ou Español, mantendo paridade entre os três idiomas.
3. Descreva a rota: cume ou colo, faixa de altitude, exposição, superfície da trilha, travessias e abrigos.
4. Informe o quadro de chuva: início, intensidade, duração, nível de congelamento, vento e chuva recente.
5. Transforme a leitura em decisões: sair mais cedo, encurtar a rota, levar bastões, camada seca extra ou adiar.

### Como o Montanhista lê a chuva
- **Início × exposição:** chuva antes de uma crista exposta pesa mais que na descida pela mata.
- **Intensidade e superfície:** garoa em lajes de granito, calcário molhado, lama e cascalho mudam o apoio de formas distintas.
- **Acúmulo:** 5 mm em uma hora, 20 mm no dia e três dias molhados são problemas diferentes; o último ameaça riachos e encostas saturadas.
- **Nível de congelamento:** chuva perto de 0 °C pode virar gelo fino ou neve molhada em rocha sombreada.
- **Chuva com vento:** acelera o resfriamento e reduz a visibilidade para navegação.
- **Riachos:** podem subir em uma hora com chuva forte a montante, mesmo sob céu limpo na travessia.

### Entradas que melhoram a resposta
Nome da rota, distância, ganho de elevação, trecho crítico, horários de saída e retorno, tamanho e experiência do grupo, sistema de roupas, rotas de escape, refúgios e cobertura de celular.

### Saídas esperadas
Leitura estruturada do risco de chuva, recomendação de ir / encurtar / adiar com motivos, ajustes de equipamento, cuidados com travessias e acampamento e checklist da manhã da saída. Sem dados, o agente deve perguntar, não inventar previsão.

### Segurança
Nunca deixe uma página vencer trovões, água subindo ou um parceiro tremendo sem controle. Combine o horário de retorno antes de sair, guarde uma camada seca completa e avise alguém da rota.

### Local-first e testes
A página roda no navegador; suas notas ficam no dispositivo. Execute `node tests/run.mjs` para verificar estrutura, traduções e arquivos exigidos.

---

## Español

### Finalidad
ARA 2625 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES). Como Montañista, ayuda a leer la lluvia como variable de montaña: cómo la precipitación cambia el agarre del sendero, los cruces de arroyos, el riesgo de caída de rocas, la visibilidad, el vivac y la hora de regreso. Es un compañero de planificación, no sustituye pronósticos oficiales ni tu juicio en el campo.

### Inicio rápido
1. Abre `index.html` en el navegador o visita GitHub Pages. Sin cuenta, servidor ni compilación.
2. Elige English, Português o Español, con paridad entre los tres idiomas.
3. Describe la ruta: cumbre o collado, altitud, exposición, superficie, cruces y refugios.
4. Añade el panorama de lluvia: inicio, intensidad, duración, nivel de congelación, viento y lluvia reciente.
5. Convierte la lectura en decisiones: salir antes, acortar, llevar bastones, capa seca extra o posponer.

### Cómo lee la lluvia el Montañista
- **Inicio × exposición:** la lluvia antes de una cresta expuesta importa más que en el descenso por bosque.
- **Intensidad y superficie:** llovizna sobre granito, caliza mojada, barro y pedregal cambian el apoyo de forma distinta.
- **Acumulación:** 5 mm en una hora, 20 mm en el día y tres días mojados son problemas diferentes; el último amenaza arroyos y laderas saturadas.
- **Nivel de congelación:** lluvia cerca de 0 °C puede volverse hielo fino o nieve húmeda en roca sombreada.
- **Lluvia con viento:** acelera el enfriamiento y reduce la visibilidad.
- **Arroyos:** pueden crecer en una hora por lluvia intensa aguas arriba.

### Entradas que mejoran la respuesta
Ruta, distancia, desnivel, tramo crítico, horarios, grupo y experiencia, ropa, rutas de escape, refugios y cobertura móvil.

### Salidas esperadas
Lectura estructurada del riesgo, recomendación de ir / acortar / posponer con motivos, ajustes de equipo, cautelas en cruces y campamento y lista de verificación. Sin datos, el agente debe preguntar, no inventar un pronóstico.

### Seguridad
Ninguna página vence a los truenos, al agua creciente o a un compañero que tiembla sin control. Acuerda la hora de regreso antes de salir y avisa tu ruta a alguien.

### Local-first y pruebas
La página corre en tu navegador; tus notas quedan en tu dispositivo. Ejecuta `node tests/run.mjs` para verificar estructura, traducciones y archivos requeridos.
