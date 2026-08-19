<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Informe Tasas de Interés Colombia</title>
    <!-- Chart.js CDN -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js">
    </script>
    <style>
        /* Reset y tipografía */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
            background: #f4f7fc;
            color: #1e2a3a;
            padding: 2rem 1.5rem;
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: #ffffff;
            border-radius: 28px;
            box-shadow: 0 20px 40px -12px rgba(0, 20, 40, 0.25);
            padding: 2rem 2rem 2.5rem;
        }

        /* Encabezado */
        .header {
            margin-bottom: 2rem;
            border-bottom: 2px solid #e9eff5;
            padding-bottom: 1.5rem;
        }

        .header h1 {
            font-size: 2.2rem;
            font-weight: 600;
            color: #0b2b4a;
            letter-spacing: -0.02em;
        }

        .header .subtitle {
            font-size: 1.1rem;
            color: #2c5778;
            margin-top: 0.25rem;
            font-weight: 400;
        }

        .header .meta {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem 2rem;
            margin-top: 0.75rem;
            font-size: 0.9rem;
            color: #3d5e7a;
        }

        .header .meta span {
            background: #eef3f9;
            padding: 0.2rem 0.9rem;
            border-radius: 30px;
        }

        /* Pestañas */
        .tabs {
            display: flex;
            flex-wrap: wrap;
            gap: 0.4rem;
            margin-bottom: 2rem;
            border-bottom: 2px solid #dce5ef;
            padding-bottom: 0.25rem;
        }

        .tab-btn {
            background: transparent;
            border: none;
            padding: 0.7rem 1.5rem;
            font-size: 0.95rem;
            font-weight: 500;
            color: #3e5f7b;
            border-radius: 40px;
            cursor: pointer;
            transition: all 0.2s;
            margin-bottom: -2px;
            border-bottom: 3px solid transparent;
        }

        .tab-btn:hover {
            background: #eaf0f7;
            color: #0b2b4a;
        }

        .tab-btn.active {
            background: #eaf0f7;
            color: #0b2b4a;
            border-bottom-color: #1f7b9c;
            font-weight: 600;
        }

        .tab-content {
            display: none;
            animation: fade 0.25s ease;
        }

        .tab-content.active {
            display: block;
        }

        @keyframes fade {
            0% {
                opacity: 0.4;
                transform: translateY(6px);
            }
            100% {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Tarjetas y contenido */
        .card {
            background: #f9fcff;
            border-radius: 18px;
            padding: 1.5rem 1.8rem;
            margin-bottom: 1.8rem;
            border: 1px solid #e5edf5;
            box-shadow: 0 2px 6px rgba(0, 30, 60, 0.04);
        }

        .card h2 {
            font-size: 1.5rem;
            font-weight: 600;
            color: #0b2b4a;
            margin-bottom: 0.75rem;
        }

        .card h3 {
            font-size: 1.2rem;
            font-weight: 600;
            color: #1f4b6e;
            margin: 1.2rem 0 0.5rem;
        }

        .card h4 {
            font-size: 1rem;
            font-weight: 600;
            color: #1f4b6e;
            margin: 1rem 0 0.25rem;
        }

        .card p {
            margin-bottom: 0.8rem;
            color: #1e2a3a;
        }

        .card ul,
        .card ol {
            padding-left: 1.5rem;
            margin-bottom: 0.8rem;
        }

        .card li {
            margin-bottom: 0.3rem;
        }

        .badge {
            display: inline-block;
            background: #d8e6f2;
            color: #0b2b4a;
            border-radius: 40px;
            padding: 0.1rem 1rem;
            font-size: 0.8rem;
            font-weight: 500;
        }

        /* Tablas */
        .table-wrap {
            overflow-x: auto;
            margin: 1rem 0;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.9rem;
            background: white;
            border-radius: 14px;
            overflow: hidden;
            box-shadow: 0 1px 4px rgba(0, 0, 0, 0.04);
        }

        th {
            background: #e3ecf5;
            color: #0b2b4a;
            font-weight: 600;
            padding: 0.7rem 0.8rem;
            text-align: left;
            border-bottom: 2px solid #c3d6e8;
        }

        td {
            padding: 0.6rem 0.8rem;
            border-bottom: 1px solid #e3ecf5;
            vertical-align: top;
        }

        tr:last-child td {
            border-bottom: none;
        }

        .highlight-blue {
            background: #eaf3fb;
        }

        /* Gráfico */
        .chart-container {
            position: relative;
            height: 320px;
            margin: 1.2rem 0 1.8rem;
        }

        /* Footer */
        .footer {
            margin-top: 2.5rem;
            font-size: 0.8rem;
            color: #4e6d88;
            border-top: 1px solid #dce5ef;
            padding-top: 1.2rem;
            text-align: center;
        }

        /* Responsive */
        @media (max-width: 700px) {
            body {
                padding: 1rem 0.8rem;
            }
            .container {
                padding: 1.2rem 1rem;
            }
            .header h1 {
                font-size: 1.6rem;
            }
            .tab-btn {
                padding: 0.5rem 1rem;
                font-size: 0.85rem;
            }
            .card {
                padding: 1rem 1.2rem;
            }
            .chart-container {
                height: 240px;
            }
        }
    </style>
</head>
<body>

    <div class="container">

        <!-- ENCABEZADO -->
        <div class="header">
            <h1>📊 Tasas de Interés en Colombia</h1>
            <div class="subtitle">Evolución, inflación y crecimiento económico (2014–2026)</div>
            <div class="meta">
                <span>📅 Agosto 2026</span>
                <span>👥 Diana Benítez · Guillermo Bartolo · Luis Martínez</span>
                <span>🏛 Administración Pública</span>
            </div>
        </div>

        <!-- PESTAÑAS -->
        <div class="tabs" role="tablist">
            <button class="tab-btn active" data-tab="tab1" role="tab">Definiciones</button>
            <button class="tab-btn" data-tab="tab2" role="tab">Evolución</button>
            <button class="tab-btn" data-tab="tab3" role="tab">Inflación &amp; PIB</button>
            <button class="tab-btn" data-tab="tab4" role="tab">Conclusiones</button>
            <button class="tab-btn" data-tab="tab5" role="tab">Bibliografía</button>
        </div>

        <!-- CONTENIDO DE PESTAÑAS -->

        <!-- TAB 1: DEFINICIONES -->
        <div id="tab1" class="tab-content active" role="tabpanel">
            <div class="card">
                <h2>📌 Marco conceptual</h2>
                <p>En el sistema financiero colombiano coexisten distintos tipos de tasas de interés, cada una con una función específica: unas son fijadas por la autoridad monetaria como instrumento de política (TPM), otras surgen de la interacción del mercado (DTF e IBR) y otra opera como límite legal para proteger al consumidor financiero (tasa de usura).</p>
            </div>

            <div class="card">
                <h3>Tabla 1. Tipos de tasas de interés en Colombia</h3>
                <div class="table-wrap">
                    <table>
                        <thead>
                            <tr><th>Tasa</th><th>Definición y función</th></tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td><strong>Tasa de referencia (TPM)</strong></td>
                                <td>Principal herramienta de política monetaria del Banco de la República. La fija la Junta Directiva (JDBR) para influir en la inflación y en la actividad económica; es la tasa a la que el Emisor presta o recibe dinero de las entidades financieras, generalmente a un día. También se conoce como tasa de intervención o tasa de política monetaria.</td>
                            </tr>
                            <tr>
                                <td><strong>DTF</strong></td>
                                <td>Depósito a Término Fijo. Promedio ponderado de las tasas efectivas de captación a 90 días que reconocen los bancos, corporaciones financieras y compañías de financiamiento por los CDT. Funciona como indicador de referencia del costo del dinero a corto plazo; está en proceso de transición hacia el IBR como referente principal de liquidez.</td>
                            </tr>
                            <tr>
                                <td><strong>IBR</strong></td>
                                <td>Indicador Bancario de Referencia. Tasa de interés de corto plazo para el peso colombiano que refleja el precio al que un grupo de bancos participantes está dispuesto a ofrecer o captar recursos en el mercado interbancario (overnight, 1, 3, 6 y 12 meses). Se actualiza diariamente, a diferencia de la DTF, que es semanal.</td>
                            </tr>
                            <tr>
                                <td><strong>Tasa de usura</strong></td>
                                <td>Interés máximo que puede cobrar legalmente una entidad financiera o particular. Se calcula como 1,5 veces el Interés Bancario Corriente (IBC) certificado por la Superintendencia Financiera de Colombia para cada modalidad de crédito (consumo y ordinario, comercial, microcrédito, etc.). Cobrar por encima de este límite constituye el delito de usura. <br /> <span class="badge">Agosto 2026: 29,66% E.A.</span></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p style="font-size:0.9rem; margin-top:0.5rem;">Fuente: Banco de la República, Superintendencia Financiera.</p>
            </div>

            <div class="card">
                <h3>Definiciones complementarias</h3>
                <p><strong>TPM:</strong> Fijada por la Junta Directiva, ancla todas las demás tasas del sistema. A través de ella, el Emisor influye en las tasas activas y pasivas, en el tipo de cambio y en las decisiones de consumo e inversión.</p>
                <p><strong>DTF:</strong> Refleja el costo al que las entidades captan recursos a través de CDT a 90 días. Su relevancia ha disminuido frente al IBR.</p>
                <p><strong>IBR:</strong> Nace en 2008, calculado con cotizaciones diarias de un grupo de bancos seleccionados bajo la metodología CAMEL. Capta con mayor rapidez los cambios en la política monetaria.</p>
                <p><strong>Tasa de usura:</strong> Certificada por la Superintendencia Financiera con base en el IBC. Para agosto de 2026, el IBC fue 19,77% E.A., fijando la usura en 29,66% E.A., su nivel más alto desde agosto de 2024.</p>
            </div>
        </div>

        <!-- TAB 2: EVOLUCIÓN -->
        <div id="tab2" class="tab-content" role="tabpanel">
            <div class="card">
                <h2>📈 Evolución de la Tasa de Referencia (2014–2026)</h2>
                <p>Con base en los comunicados de la Junta Directiva del Banco de la República, se reconstruyó la serie de la tasa de intervención. El gráfico muestra la TPM junto con la inflación anual (IPC) reportada por el DANE.</p>

                <div class="chart-container">
                    <canvas id="chartTasaInflacion" width="800" height="350"></canvas>
                </div>
                <p style="font-size:0.85rem; color:#3d5e7a;">Fuente: elaboración propia con datos del Banco de la República y DANE.</p>
            </div>

            <div class="card">
                <h3>Tabla 2. Etapas de la política monetaria</h3>
                <div class="table-wrap">
                    <table>
                        <thead>
                            <tr><th>Periodo</th><th>Etapa</th><th>Rango TPM</th><th>Contexto</th></tr>
                        </thead>
                        <tbody>
                            <tr><td>2014–2016</td><td>Alza moderada</td><td>3,25% → 7,75%</td><td>Choque de precios de alimentos (El Niño), depreciación del peso por caída del petróleo y traspaso cambiario a la inflación (IPC 2015: 6,77%).</td></tr>
                            <tr><td>2017–2019</td><td>Ciclo de recortes</td><td>7,50% → 4,25%</td><td>Convergencia de inflación hacia la meta, desaceleración del crecimiento y necesidad de estímulo monetario.</td></tr>
                            <tr><td>2020</td><td>Recortes por pandemia</td><td>4,25% → 1,75%</td><td>COVID-19: caída histórica del PIB (-7,2%), inflación muy baja (1,61%) y política expansiva; mínimo histórico de la TPM.</td></tr>
                            <tr><td>Oct 2021 – May 2023</td><td>Ciclo de alzas</td><td>1,75% → 13,25%</td><td>14 incrementos consecutivos (+1.150 pbs). Presiones inflacionarias pospandemia, choques de oferta, depreciación; inflación llegó a 13,12% (2022) y pico de 13,34% (mar-2023).</td></tr>
                            <tr><td>Dic 2023 – Dic 2025</td><td>Ciclo de recortes</td><td>13,00% → 9,25%</td><td>Reducción acumulada de 400 pbs. Inflación cedió de 9,28% (2023) a 5,10% (2025), pero por encima de la meta de 3%.</td></tr>
                            <tr><td>2026 (en curso)</td><td>Nuevo ciclo de alzas</td><td>9,25% → 12,00%</td><td>Inflación dejó de bajar y repuntó por incremento del salario mínimo, estímulo fiscal y demanda interna; Banco retomó alzas desde febrero de 2026.</td></tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <div class="card">
                <h3>Valores extremos del periodo</h3>
                <ul>
                    <li><strong>Máximo:</strong> 13,25% E.A. (mayo de 2023), al cierre del ciclo de alzas iniciado en octubre de 2021.</li>
                    <li><strong>Mínimo:</strong> 1,75% E.A. (septiembre 2020 – septiembre 2021), respuesta a la contracción por la pandemia.</li>
                    <li><strong>Vigente (agosto 2026):</strong> 12,00% E.A. desde el 30 de junio de 2026, tras un incremento de 75 puntos básicos.</li>
                </ul>
                <p><strong>Lectura de cada etapa:</strong> El periodo de tasas bajas (2014–2021) se profundizó con la pandemia. El ciclo de alzas (2021–2023) fue el más pronunciado en décadas. La estabilización (2024–2025) permitió recortes, pero en 2026 la inflación repuntó y se retomaron las alzas, evidenciando que la política monetaria no es lineal.</p>
            </div>
        </div>

        <!-- TAB 3: INFLACIÓN Y PIB -->
        <div id="tab3" class="tab-content" role="tabpanel">
            <div class="card">
                <h2>🔗 Relación entre tasas, inflación y crecimiento</h2>
                <p><strong>Esquema de inflación objetivo:</strong> Desde 1999, Colombia adoptó una meta puntual de 3% anual con rango de tolerancia ±1 p.p. La tasa de referencia es el principal instrumento para anclar expectativas y guiar la inflación hacia la meta en un horizonte de 18–24 meses.</p>
                <p><strong>Mecanismo de transmisión:</strong> Un incremento de la TPM encarece el crédito, desestimula consumo e inversión, reduce demanda agregada y modera la inflación con rezago. Una reducción tiene el efecto contrario.</p>
                <p><strong>Trade-off con el crecimiento:</strong> Una tasa alta controla la inflación pero puede desacelerar el PIB (ej. 2023: crecimiento 0,7%). Una tasa baja estimula la actividad pero puede generar sobrecalentamiento (ej. repunte de 2026).</p>
            </div>

            <div class="card">
                <h3>Tabla 3. TPM, inflación y crecimiento del PIB</h3>
                <div class="table-wrap">
                    <table>
                        <thead>
                            <tr><th>Año</th><th>TPM cierre año</th><th>Inflación (IPC)</th><th>Crecimiento PIB</th><th>Tasa real aprox.*</th></tr>
                        </thead>
                        <tbody>
                            <tr><td>2019</td><td>4,25%</td><td>3,80%</td><td>3,2%</td><td>+0,45 p.p.</td></tr>
                            <tr><td>2020</td><td>1,75%</td><td>1,61%</td><td>-7,2%</td><td>+0,14 p.p.</td></tr>
                            <tr><td>2021</td><td>3,00%</td><td>5,62%</td><td>10,8%</td><td>-2,62 p.p.</td></tr>
                            <tr><td>2022</td><td>12,00%</td><td>13,12%</td><td>7,3%</td><td>-1,12 p.p.</td></tr>
                            <tr><td>2023</td><td>13,00%</td><td>9,28%</td><td>0,7%</td><td>+3,72 p.p.</td></tr>
                            <tr><td>2024</td><td>9,50%</td><td>5,20%</td><td>1,7%</td><td>+4,30 p.p.</td></tr>
                            <tr><td>2025</td><td>9,25%</td><td>5,10%</td><td>≈2,6% (proy.)</td><td>+4,15 p.p.</td></tr>
                        </tbody>
                    </table>
                </div>
                <p style="font-size:0.85rem; margin-top:0.3rem;">* Tasa real aproximada = TPM cierre de año − inflación anual. Es una estimación simplificada con fines ilustrativos. Fuente: Banco de la República, DANE.</p>
            </div>

            <div class="card">
                <h3>Análisis de la tasa real</h3>
                <ul>
                    <li><strong>2021–2022:</strong> Tasa real negativa. Aunque el Banco elevó la TPM, la inflación creció más rápido, incentivando el consumo y retroalimentando presiones de precios.</li>
                    <li><strong>2023–2025:</strong> Tasa real positiva (superior a 3–4 p.p.), reflejando una postura contractiva que logró reducir la inflación de 13,12% a 5,10%, aunque a costa de un menor crecimiento en 2023.</li>
                    <li><strong>Impacto del ciclo de alzas (2021–2023):</strong> El efecto contractivo se sintió con rezago en 2023, cuando el crecimiento cayó a 0,7%, coincidiendo con la tasa real más restrictiva.</li>
                    <li><strong>Recuperación pospandemia:</strong> La tasa en mínimo histórico (1,75%) sostuvo la demanda agregada y facilitó la rápida recuperación del PIB, pero también contribuyó al repunte inflacionario de 2022.</li>
                </ul>
            </div>
        </div>

        <!-- TAB 4: CONCLUSIONES -->
        <div id="tab4" class="tab-content" role="tabpanel">
            <div class="card">
                <h2>✅ Conclusiones</h2>
                <ul>
                    <li>Colombia cuenta con un sistema de tasas de interés diferenciado por función: TPM como instrumento de política, DTF e IBR como referentes de captación, y tasa de usura como límite legal de protección al consumidor.</li>
                    <li>En la última década, la TPM ha transitado por ciclos amplios y no lineales: de niveles moderados (2014–2019) a un mínimo histórico de 1,75% durante la pandemia, hasta un máximo de 13,25% en 2023, y un nuevo ciclo de alzas en 2026 ante el repunte inflacionario.</li>
                    <li>La relación entre tasas, inflación y crecimiento confirma el trade-off característico: tasas reales negativas (2021–2022) coincidieron con alto crecimiento pero inflación creciente, mientras que la postura contractiva (2023–2025) moderó la inflación a costa de un crecimiento más débil, especialmente en 2023.</li>
                    <li>El nue
