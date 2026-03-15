# ehm_streamlit.py
import streamlit as st
import pandas as pd
import plotly.graph_objects as go

st.set_page_config(page_title="EHM Skywise Mini Dashboard", layout="wide")

st.title("📊 Engine Health Monitoring (EHM) - Skywise Mini Dashboard")

# ===== Input Form =====
with st.form("cycle_form"):
    st.subheader("Input Data Cycle")
    col1, col2, col3 = st.columns(3)
    with col1:
        date = st.date_input("Tanggal")
        reg = st.text_input("Aircraft Reg")
        engine = st.text_input("Engine Number")
    with col2:
        route = st.text_input("Route", "CGK-DPS")
        egt = st.number_input("EGT (°C)", min_value=0.0, max_value=1200.0, value=650.0)
        n1 = st.number_input("N1 (%)", min_value=0.0, max_value=120.0, value=97.0)
    with col3:
        n2 = st.number_input("N2 (%)", min_value=0.0, max_value=120.0, value=65.0)
        oilP = st.number_input("Oil Pressure (psid)", min_value=0.0, max_value=100.0, value=45.0)
        oilT = st.number_input("Oil Temp (°C)", min_value=0.0, max_value=200.0, value=80.0)
        vib = st.number_input("Vibration (IPS)", min_value=0.0, max_value=10.0, value=1.2)
        fuel = st.number_input("Fuel Flow (ffph)", min_value=0.0, max_value=6000.0, value=5000.0)

    submitted = st.form_submit_button("Tambah Cycle")

# ===== Initialize session state =====
if "cycles" not in st.session_state:
    st.session_state.cycles = []

# ===== Analysis Function =====
def analyze_cycle(cycle):
    alerts = []
    status = "NORMAL"
    recommendation = "-"
    score = 100

    # EGT
    if cycle['EGT'] >= 950:
        alerts.append("EGT Overlimit")
        status = "WARNING"
        recommendation = "Inspect turbine & fuel nozzle"
        score -= 30
    elif cycle['EGT'] >= 900:
        alerts.append("EGT High")
        if status != "WARNING":
            status = "CAUTION"
            recommendation = "Check combustion efficiency"
            score -= 15

    # Oil Pressure
    if cycle['OilP'] < 40:
        alerts.append("Low Oil Pressure")
        status = "WARNING"
        recommendation = "Check oil pump"
        score -= 25
    elif cycle['OilP'] < 45:
        if status != "WARNING":
            alerts.append("Oil Pressure Slightly Low")
            status = "CAUTION"
            score -= 10
    elif 50 < cycle['OilP'] <= 60:
        if status != "WARNING":
            alerts.append("High Oil Pressure")
            status = "CAUTION"
            recommendation = "Monitor engine"
            score -= 10
    elif cycle['OilP'] > 60:
        alerts.append("Oil Pressure Over Maximum")
        status = "WARNING"
        recommendation = "Immediate maintenance"
        score -= 25

    # Vibration
    if cycle['Vibration'] >= 4:
        alerts.append("High Engine Vibration")
        status = "WARNING"
        recommendation = "Rotor balancing"
        score -= 20
    elif cycle['Vibration'] >= 2.5:
        if status != "WARNING":
            alerts.append("Vibration Slightly High")
            status = "CAUTION"
            score -= 10

    # Fuel Flow
    if cycle['FuelFlow'] > 5160:
        alerts.append("Fuel Burn Inefficient")
        if status != "WARNING":
            status = "CAUTION"
            recommendation = "Inspect fuel nozzle"
            score -= 10

    cycle.update({
        "Alerts": ", ".join(alerts) if alerts else "-",
        "Status": status,
        "Recommendation": recommendation,
        "Score": score
    })
    return cycle

# ===== Add new cycle =====
if submitted:
    new_cycle = {
        "Date": str(date),
        "Reg": reg,
        "Engine": engine,
        "Route": route,
        "EGT": egt,
        "N1": n1,
        "N2": n2,
        "OilP": oilP,
        "OilT": oilT,
        "Vibration": vib,
        "FuelFlow": fuel
    }
    new_cycle = analyze_cycle(new_cycle)
    st.session_state.cycles.append(new_cycle)
    st.success(f"Cycle untuk {reg} Engine {engine} berhasil ditambahkan!")

# ===== Display Table =====
if st.session_state.cycles:
    st.subheader("📋 Tabel Engine Health Monitoring")
    df = pd.DataFrame(st.session_state.cycles)
    st.dataframe(df.style.applymap(lambda x: 'background-color: #ffcccc' if x in ['WARNING'] 
                                   else 'background-color: #fff3cd' if x in ['CAUTION'] 
                                   else 'background-color: #ccffcc' if x in ['NORMAL'] else '',
                                   subset=['Status']))

# ===== Charts =====
if st.session_state.cycles:
    st.subheader("📈 Grafik Tren Parameter")
    df = pd.DataFrame(st.session_state.cycles)
    
    fig_egt = go.Figure()
    fig_egt.add_trace(go.Scatter(x=df['Date'], y=df['EGT'], mode='lines+markers',
                                 line=dict(color='black'), marker=dict(color=['red' if v>=950 else 'orange' if v>=900 else 'green' for v in df['EGT']])))
    fig_egt.update_layout(title="EGT (°C)", yaxis_title="°C")
    st.plotly_chart(fig_egt, use_container_width=True)

    fig_oil = go.Figure()
    fig_oil.add_trace(go.Scatter(x=df['Date'], y=df['OilP'], mode='lines+markers',
                                 line=dict(color='black'), marker=dict(color=['red' if v<40 or v>60 else 'orange' if 40<=v<45 or 50<v<=60 else 'green' for v in df['OilP']])))
    fig_oil.update_layout(title="Oil Pressure (psid)", yaxis_title="psid")
    st.plotly_chart(fig_oil, use_container_width=True)

    fig_vib = go.Figure()
    fig_vib.add_trace(go.Scatter(x=df['Date'], y=df['Vibration'], mode='lines+markers',
                                 line=dict(color='black'), marker=dict(color=['red' if v>=4 else 'orange' if v>=2.5 else 'green' for v in df['Vibration']])))
    fig_vib.update_layout(title="Vibration (IPS)", yaxis_title="IPS")
    st.plotly_chart(fig_vib, use_container_width=True)