Insaurance-new-buisness-forcaster
Cheach the forcast of new buisness for insaurance ,
How to run:
git clone https://github.com/chayanpaul-rgb/Insaurance-new-buisness-forcaster.git
cd Insaurance-new-buisness-forcaster

python -m venv venv
venv\Scripts\Activate.ps1
pip install -r Requirements.txt
python -m streamlit run app.py
pip install -r requirements.txt
Keep master_sales_data.csv in the same folder as app.py.(To run in Vs code)

Note: prophet can take a couple of minutes to install the first time (it pulls in a small C++ compiler toolchain called cmdstan). This is normal, just let it finish.
