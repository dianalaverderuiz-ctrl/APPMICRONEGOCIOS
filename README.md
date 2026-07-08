# APPMICRONEGOCIOS
Ayuda a crear el CCE de los micronegocios
# APPMICRONEGOCIOS
Ayuda a crear el CCE de los micronegocios
# ==============================================================================
# PROTOTIPO DE PRODUCTO MVP: AGENTE FINANCIERO MÓVIL EN STREAMLIT
# ==============================================================================
import streamlit as st
import pandas as pd
from datetime import datetime, timedelta

# 1. Configuración de la página (Simulación de Pantalla Móvil)
st.set_page_config(page_title="Asesor IA - Micronegocio", page_icon="📲", layout="centered")

# 2. Inicialización del Estado de la Aplicación (Session State)
if "configurado" not in st.session_state:
    st.session_state.configurado = False
    st.session_state.nombre = ""
    st.session_state.negocio = ""
    st.session_state.dia_actual = 1
    st.session_state.caja_efectivo = 500000
    st.session_state.cuentas_por_cobrar = 0
    st.session_state.cuentas_por_pagar_proveedores = 0
    st.session_state.inventario_acumulado = 1200000
    st.session_state.bitacora_transacciones = []
    st.session_state.historial_interno = [] # Pila LIFO para deshacer/corregir

# Funciones de control de fecha simulada
def obtener_fecha_str():
    fecha_base = datetime(2026, 6, 1)
    return (fecha_base + timedelta(days=st.session_state.dia_actual - 1)).strftime("%d/%m/%Y")

# ==============================================================================
# INTERFAZ 1: PANTALLA DE BIENVENIDA E INSTALACIÓN DEL PERFIL
# ==============================================================================
if not st.session_state.configurado:
    st.title("📲 Instalación de tu Asesor Financiero")
    st.write("Configura el perfil de tu micronegocio para iniciar el cuaderno digital.")
    
    nombre_in = st.text_input("¿Cuál es tu nombre?", placeholder="Ej. Diana")
    negocio_in = st.text_input("¿Cómo se llama tu negocio?", placeholder="Ej. Tienda Caribe")
    
    if st.button("Activar e Instalar App", type="primary"):
        if nombre_in and negocio_in:
            st.session_state.nombre = nombre_in.strip().capitalize()
            st.session_state.negocio = negocio_in.strip().upper()
            st.session_state.configurado = True
            st.rerun()
        else:
            st.error("Por favor completa ambos campos para continuar.")

# ==============================================================================
# INTERFAZ 2: ENTORNO OPERATIVO DIARIO (PANTALLA PRINCIPAL)
# ==============================================================================
else:
    st.title(f"🏢 {st.session_state.negocio}")
    st.subheader(f"👋 ¡Ajá, {st.session_state.nombre}! Bienvenido al Día {st.session_state.dia_actual}")
    
    # KIPs de Caja en la parte superior de la App
    col_caja, col_cart = st.columns(2)
    col_caja.metric("💵 Efectivo en Caja", f"${st.session_state.caja_efectivo:,}")
    col_cart.metric("💸 Cuentas por Cobrar", f"${st.session_state.cuentas_por_cobrar:,}")
    
    st.info(f"📅 **Fecha del Calendario:** {obtener_fecha_str()}")

    # --- DISPARADOR DE ALERTAS SEMANALES AUTOMÁTICAS ---
    if st.session_state.dia_actual in [7, 14, 21, 28]:
        st.warning("⚠️ **ALERTA TEMPRANA SEMANAL DE LA IA:** Evaluando tu flujo de caja de los últimos 7 días... "
                   "Detectamos presiones por costos fijos acumulados. Te sugerimos revisar las observaciones de tus "
                   "gastos de energía eléctrica o empujar el recaudo de cartera para mantener la liquidez.")

    st.markdown("---")
    st.write("### 📝 ¿Qué movimiento deseas registrar hoy?")
    
    # Formulario guiado por preguntas cerradas
    opcion = st.selectbox("Selecciona el tipo de operación:", [
        "Venta de Contado", 
        "Venta a Crédito (Fíado)", 
        "Recaudo (Cliente paga deuda)", 
        "Compra de Mercancía/Insumos", 
        "Gastos (Servicios, Nómina, Arriendo)"
    ])
    
    with st.form("formulario_registro", clear_on_submit=True):
        if opcion == "Venta de Contado":
            cliente = st.text_input("Nombre del Cliente:")
            articulo = st.text_input("Artículo vendido:")
            monto = st.number_input("Monto total de la venta ($):", min_value=0, step=1000)
            
            if st.form_submit_button("Guardar Venta Contado"):
                st.session_state.caja_efectivo += monto
                reg = {"fecha": obtener_fecha_str(), "tipo": "Venta Contado", "monto": monto, "detalle": f"Cliente: {cliente} | Articulo: {articulo}"}
                st.session_state.bitacora_transacciones.append(reg)
                st.session_state.historial_interno.append(("venta_contado", reg))
                st.success("✔ Venta de contado guardada.")
                st.rerun()

        elif opcion == "Venta a Crédito (Fíado)":
            cliente = st.text_input("Nombre del Cliente:")
            articulo = st.text_input("Artículo fiado:")
            cantidad = st.number_input("Cantidad:", min_value=1, step=1)
            monto = st.number_input("Monto Total Fíado ($):", min_value=0, step=1000)
            
            if st.form_submit_button("Guardar Fíado"):
                st.session_state.cuentas_por_cobrar += monto
                reg = {"fecha": obtener_fecha_str(), "tipo": "Venta Crédito", "monto": monto, "detalle": f"Cliente: {cliente} | {cantidad} u. de {articulo}"}
                st.session_state.bitacora_transacciones.append(reg)
                st.session_state.historial_interno.append(("venta_credito", reg))
                st.success(f"✔ Fíado anotado a nombre de {cliente}.")
                st.rerun()

        elif opcion == "Recaudo (Cliente paga deuda)":
            cliente = st.text_input("Nombre del Cliente que paga:")
            monto = st.number_input("Monto que abona o paga ($):", min_value=0, step=1000)
            
            if st.form_submit_button("Registrar Recaudo"):
                st.session_state.caja_efectivo += monto
                st.session_state.cuentas_por_cobrar = max(0, st.session_state.cuentas_por_cobrar - monto)
                reg = {"fecha": obtener_fecha_str(), "tipo": "Recaudo Cartera", "monto": monto, "detalle": f"Cliente: {cliente} pagó deuda"}
                st.session_state.bitacora_transacciones.append(reg)
                st.session_state.historial_interno.append(("recaudo", reg))
                st.success("✔ Recaudo inyectado a caja.")
                st.rerun()

        elif opcion == "Compra de Mercancía/Insumos":
            proveedor = st.text_input("Nombre del Proveedor:")
            tipo_pago = st.radio("Método de Pago:", ["Contado", "Crédito"])
            insumo = st.text_input("Tipo de Mercancía o Insumo:")
            monto = st.number_input("Monto de la compra ($):", min_value=0, step=1000)
            
            if st.form_submit_button("Guardar Compra"):
                st.session_state.inventario_acumulado += monto
                if tipo_pago == "Contado":
                    st.session_state.caja_efectivo -= monto
                else:
                    st.session_state.st.session_state.cuentas_por_pagar_proveedores += monto
                reg = {"fecha": obtener_fecha_str(), "tipo": f"Compra {tipo_pago}", "monto": monto, "detalle": f"Prov: {proveedor} | Insumo: {insumo}"}
                st.session_state.bitacora_transacciones.append(reg)
                st.session_state.historial_interno.append(("compra_mercancia", reg))
                st.success("✔ Compra cargada al stock.")
                st.rerun()

        elif opcion == "Gastos (Servicios, Nómina, Arriendo)":
            tipo_gasto = st.selectbox("Tipo de Gasto:", ["Servicio público", "Nómina", "Arriendo"])
            monto = st.number_input("Monto del gasto ($):", min_value=0, step=1000)
            observacion = st.text_input("Observaciones / Notas de control:", placeholder="Ej. Pago recibo de luz Air-e, tarifa alta")
            
            if st.form_submit_button("Guardar Gasto"):
                st.session_state.caja_efectivo -= monto
                reg = {"fecha": obtener_fecha_str(), "tipo": f"Gasto {tipo_gasto}", "monto": monto, "detalle": f"Nota: {observacion}"}
                st.session_state.bitacora_transacciones.append(reg)
                st.session_state.historial_interno.append(("gasto", reg))
                st.success(f"✔ Gasto de {tipo_gasto} registrado.")
                st.rerun()

    # --- BOTONES OPERATIVOS DE LÍNEA DE TIEMPO ---
    st.markdown("---")
    col_av, col_corr, col_mes = st.columns(3)
    
    # 1. Avanzar Día
    if col_av.button("⏩ Avanzar Día", use_container_width=True):
        if st.session_state.dia_actual < 30:
            st.session_state.dia_actual += 1
            st.rerun()
            
    # 2. Módulo Resiliente: Deshacer / Corregir registro
    if col_corr.button("✏️ Corregir Último", use_container_width=True, type="secondary"):
        if st.session_state.historial_interno:
            tipo_raiz, ultimo_reg = st.session_state.historial_interno.pop()
            st.session_state.bitacora_transacciones.remove(ultimo_reg)
            
            # Revertir operaciones numéricas
            if tipo_raiz == "venta_contado": st.session_state.caja_efectivo -= ultimo_reg["monto"]
            elif tipo_raiz == "venta_credito": st.session_state.cuentas_por_cobrar -= ultimo_reg["monto"]
            elif tipo_raiz == "recaudo": 
                st.session_state.caja_efectivo -= ultimo_reg["monto"]
                st.session_state.cuentas_por_cobrar += ultimo_reg["monto"]
            elif tipo_raiz == "compra_mercancia":
                st.session_state.inventario_acumulado -= ultimo_reg["monto"]
                if "Contado" in ultimo_reg["tipo"]: st.session_state.caja_efectivo += ultimo_reg["monto"]
                else: st.session_state.cuentas_por_pagar_proveedores -= ultimo_reg["monto"]
            elif tipo_raiz == "gasto": st.session_state.caja_efectivo += ultimo_reg["monto"]
            
            st.warning("🔄 Último movimiento anulado y saldos corregidos.")
            st.rerun()
        else:
            st.error("No hay registros en este ciclo para deshacer.")

    # 3. Mostrar Estados Financieros de Cierre
    if col_mes.button("📊 Balance Mensual", use_container_width=True, type="primary"):
        st.session_state.dia_actual = 30 # Forzar cierre al día 30

    # --- VISUALIZACIÓN DE LA BITÁCORA DIARIA EN LA PARTE INFERIOR ---
    if st.session_state.bitacora_transacciones:
        st.write("### 📝 Bitácora de Registros Recientes")
        df_logs = pd.DataFrame(st.session_state.bitacora_transacciones)
        st.dataframe(df_logs.tail(5), use_container_width=True)

    # ==============================================================================
    # INTERFAZ 3: AUDITORÍA AVANZADA Y CIERRE DE LOS 30 DÍAS
    # ==============================================================================
    if st.session_state.dia_actual >= 30:
        st.markdown("---")
        st.header("📋 Cuadro de Mandos y Auditoría de Cierre")
        
        # Agregación para Estados Financieros Rápidos
        df_total = pd.DataFrame(st.session_state.bitacora_transacciones) if st.session_state.bitacora_transacciones else pd.DataFrame()
        
        v_contado = sum(d["monto"] for d in st.session_state.bitacora_transacciones if d["tipo"] == "Venta Contado")
        v_credito = sum(d["monto"] for d in st.session_state.bitacora_transacciones if d["tipo"] == "Venta Crédito")
        g_totales = sum(d["monto"] for d in st.session_state.bitacora_transacciones if "Gasto" in d["tipo"])
        c_totales = sum(d["monto"] for d in st.session_state.bitacora_transacciones if "Compra" in d["tipo"])
        
        ventas_mes = v_contado + v_credito
        costo_mercancia = c_totales * 0.65
        utilidad_neta = (ventas_mes - costo_mercancia) - g_totales
        
        # Despliegue de los EEFF
        tab1, tab2, tab3 = st.tabs(["📊 Rentabilidad", "🏛️ Situación Patrimonial", "🎯 Indicadores Traducidos"])
        
        with tab1:
            st.write("### Estado de Resultados Simplificado")
            st.write(f"**(+) Ventas Totales del Periodo:** ${ventas_mes:,}")
            st.write(f"**(-) Costo Estimado de Mercancía:** ${costo_mercancia:,}")
            st.write(f"**(-) Gastos Operativos de Administración:** ${g_totales:,}")
            st.write(f"## Utilidad Neta del Mes: ${utilidad_neta:,}")
            
        with tab2:
            st.write("### Estado de Situación Financiera (Balance General)")
            st.write(f"**• Caja y Disponible:** ${st.session_state.caja_efectivo:,}")
            st.write(f"**• Cartera por Cobrar:** ${st.session_state.cuentas_por_cobrar:,}")
            st.write(f"**• Inventarios en Stock:** ${st.session_state.inventario_acumulado:,}")
            st.write(f"**• Pasivos (Proveedores):** ${st.session_state.cuentas_por_pagar_proveedores:,}")
            st.write(f"## Patrimonio Neto Real: ${(st.session_state.caja_efectivo + st.session_state.cuentas_por_cobrar + st.session_state.inventario_acumulado) - st.session_state.cuentas_por_pagar_proveedores:,}")

        with tab3:
            st.write("### Asesoría Inclusiva de la IA")
            ktno = st.session_state.inventario_acumulado + st.session_state.cuentas_por_cobrar
            st.metric("🔸 Capital de Trabajo Operativo (KTNO)", f"${ktno:,}", help="Dinero atrapado en el negocio")
            st.write("> **Traducción de la IA:** Este valor representa la riqueza que tienes congelada en tus estantes y en la calle ('fíados'). Es el motor que necesitas para abrir tu cortina comercial el próximo mes.")
            
            if utilidad_neta > 0 and st.session_state.caja_efectivo < v_credito:
                st.warning(f"💡 **Recomendación Estratégica:** ¡Ojo, {st.session_state.nombre}! Tu negocio muestra ganancias sobre el papel, pero tu caja real está baja. Tu dinero está atrapado en la calle. El próximo mes enfócate en el recaudo y ponle un freno a los fíados.")
            else:
                st.success(f"💡 **Recomendación Estratégica:** Mantienes un equilibrio óptimo entre tus utilidades y el dinero en efectivo. Sigue cuidando tu flujo de caja de la misma forma.")

        # --- BOTONES DE DRILL-DOWN (AUDITORÍA INTERACTIVA DE SALDOS) ---
        st.write("### 🔍 Auditoría de Saldos y Desglose Analítico")
        col_aud_c, col_aud_g = st.columns(2)
        
        if col_aud_c.button("🔎 Desglosar Clientes Deudores"):
            if not df_total.empty:
                df_cart = df_total[df_total["tipo"] == "Venta Crédito"]
                st.dataframe(df_cart[["fecha", "detalle", "monto"]], use_container_width=True)
            else: st.write("No hay deudas este mes.")
            
        if col_aud_g.button("🔎 Desglosar Observaciones de Gastos"):
            if not df_total.empty:
                df_gas = df_total[df_total["tipo"].str.contains("Gasto", na=False)]
                st.dataframe(df_gas[["fecha", "tipo", "detalle", "monto"]], use_container_width=True)
            else: st.write("No hay gastos este mes.")

        # Botón para restablecer el ciclo y regresar al flujo diario
        if st.button("🔙 Reiniciar Ciclo y Volver al Flujo Diario", type="primary"):
            st.session_state.dia_actual = 1
            st.rerun()
