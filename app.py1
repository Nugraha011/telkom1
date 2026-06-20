import streamlit as st
import pandas as pd
import plotly.express as px
import plotly.graph_objects as go

# 1. Konfigurasi Halaman Streamlit
st.set_page_config(
    page_title="TLKM Stock Dashboard",
    page_icon="📈",
    layout="wide",
    initial_sidebar_state="expanded"
)

# 2. Memuat dan Membersihkan Data
@st.cache_data
def load_data():
    # Membaca file sesuai nama verbatim yang diminta
    df = pd.read_csv('SAHAM - PT Telekomunikasi Indonesia Tbk (TLKM.JK) - Sheet1.csv')
    
    # Mengubah kolom Date menjadi tipe datetime (format day/month/year)
    df['Date'] = pd.to_datetime(df['Date'], format='%d/%m/%Y', errors='coerce')
    
    # Membersihkan kolom Volume (menghapus titik jika berupa string) dan mengubah ke numerik
    if df['Volume'].dtype == 'object':
        df['Volume'] = df['Volume'].astype(str).str.replace('.', '', regex=False)
    df['Volume'] = pd.to_numeric(df['Volume'], errors='coerce')
    
    # Mengurutkan berdasarkan tanggal tertua ke terbaru
    df = df.sort_values('Date').dropna(subset=['Date'])
    return df

try:
    df = load_data()
except Exception as e:
    st.error(f"Gagal memuat data: {e}. Pastikan file 'SAHAM - PT Telekomunikasi Indonesia Tbk (TLKM.JK) - Sheet1.csv' berada di folder yang sama.")
    st.stop()

# 3. Sidebar - Filter Rentang Tanggal
st.sidebar.header("🗓️ Filter Rentang Waktu")
min_date = df['Date'].min().to_pydatetime()
max_date = df['Date'].max().to_pydatetime()

start_date, end_date = st.sidebar.date_input(
    "Pilih Rentang Tanggal:",
    value=[min_date, max_date],
    min_value=min_date,
    max_value=max_date
)

# Menerapkan Filter Tanggal ke Dataframe
filtered_df = df[(df['Date'] >= pd.to_datetime(start_date)) & (df['Date'] <= pd.to_datetime(end_date))]

# 4. Halaman Utama - Judul
st.title("📈 Dashboard Analisis Saham TLKM.JK")
st.subheader("PT Telekomunikasi Indonesia Tbk")
st.markdown("Aplikasi interaktif untuk melacak kinerja historis harga saham TLKM berdasarkan rentang waktu pilihan Anda.")

st.markdown("---")

# 5. Baris Metrik Utama (KPI)
st.subheader("📊 Ringkasan Performa")
col1, col2, col3, col4 = st.columns(4)

if not filtered_df.empty:
    latest_close = filtered_df.iloc[-1]['Close']
    highest_price = filtered_df['High'].max()
    lowest_price = filtered_df['Low'].min()
    avg_volume = filtered_df['Volume'].mean()
    
    col1.metric("Harga Penutupan Terakhir", f"Rp {latest_close:,.0f}")
    col2.metric("Harga Tertinggi (Periode Ini)", f"Rp {highest_price:,.0f}")
    col3.metric("Harga Terendah (Periode Ini)", f"Rp {lowest_price:,.0f}")
    col4.metric("Rata-rata Volume Harian", f"{avg_volume:,.0f}")
else:
    st.warning("Tidak ada data pada rentang tanggal yang dipilih.")

st.markdown("---")

# 6. Pembuatan Tab untuk Organisasi Konten
tab1, tab2, tab3 = st.tabs(["📈 Grafik Interaktif", "📋 Tabel Data Historis", "ℹ️ Informasi Kolom"])

with tab1:
    if not filtered_df.empty:
        # Grafik 1: Pergerakan Harga Saham (Close & Adj Close)
        st.write("### 📉 Tren Harga Saham")
        price_option = st.radio("Pilih Tampilan Harga:", ["Harga Penutupan (Close)", "Harga Penutupan Disesuaikan (Adj Close)", "Keduanya"], horizontal=True)
        
        fig_price = go.Figure()
        if price_option in ["Harga Penutupan (Close)", "Keduanya"]:
            fig_price.add_trace(go.Scatter(x=filtered_df['Date'], y=filtered_df['Close'], mode='lines', name='Close', line=dict(color='#E63946')))
        if price_option in ["Harga Penutupan Disesuaikan (Adj Close)", "Keduanya"]:
            fig_price.add_trace(go.Scatter(x=filtered_df['Date'], y=filtered_df['Adj Close'], mode='lines', name='Adj Close', line=dict(color='#457B9D', dash='dash')))
            
        fig_price.update_layout(
            title="Pergerakan Harga Saham TLKM (IDR)",
            xaxis_title="Tanggal",
            yaxis_title="Harga (Rp)",
            hovermode="x unified",
            legend=dict(orientation="h", yanchor="bottom", y=1.02, xanchor="right", x=1)
        )
        st.plotly_chart(fig_price, use_container_width=True)
        
        # Grafik 2: Volume Perdagangan
        st.write("### 📊 Volume Perdagangan Harian")
        fig_volume = px.bar(
            filtered_df, 
            x='Date', 
            y='Volume', 
            title="Volume Transaksi Saham TLKM",
            labels={'Volume': 'Lembar Saham', 'Date': 'Tanggal'}
        )
        fig_volume.update_traces(marker_color='#2A9D8F')
        st.plotly_chart(fig_volume, use_container_width=True)

with tab2:
    st.write("### 🔍 Dataset Historis Terfilter")
    # Menampilkan DataFrame dengan format tanggal yang rapi
    display_df = filtered_df.copy()
    display_df['Date'] = display_df['Date'].dt.strftime('%Y-%m-%d')
    st.dataframe(display_df, use_container_width=True)
    
    # Tombol Download Data Terfilter
    csv_data = filtered_df.to_csv(index=False).encode('utf-8')
    st.download_button(
        label="📥 Unduh Data Terfilter (.csv)",
        data=csv_data,
        file_name='TLKM_filtered_data.csv',
        mime='text/csv'
    )

with tab3:
    st.write("### ℹ️ Penjelasan Istilah Kolom")
    st.markdown("""
    - **Date**: Tanggal pencatatan pasar saham.
    - **Open**: Harga pembukaan saham pada hari perdagangan tersebut.
    - **High**: Harga tertinggi saham yang dicapai selama hari perdagangan.
    - **Low**: Harga terendah saham yang terjadi selama hari perdagangan.
    - **Close**: Harga penutupan resmi saham pada akhir hari perdagangan.
    - **Adj Close**: Harga penutupan yang disesuaikan setelah memperhitungkan semua tindakan korporasi seperti pembagian dividen atau *stock split*.
    - **Volume**: Jumlah lembar saham yang ditransaksikan (diperjualbelikan) pada hari tersebut.
    """)