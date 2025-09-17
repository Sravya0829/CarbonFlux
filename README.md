# CarbonFlux
Time Series Forecasting of Carbon Fluxes with LSTMs

This project builds and trains Long Short Term Memory (LSTM) models to forecast ecosystem carbon flux variables (Net Ecosystem Exchange (NEE), Gross Primary Productivity (GPP), and Ecosystem Respiration (Reco)) using global FLUXNET site data.

This project merges data from ~200 FLUXNET sites into a unified dataset, applying cleaning, scaling, and train/validation/test splits. The LSTM model supports configurable hidden layers, dropout, and weight decay to improve generalization, while performance is evaluated through loss curves and R² metrics. To better understand both the data and model outputs, the project includes seasonal decomposition, correlation heatmaps, and time-series visualizations of predicted vs. observed fluxes. Together, these tools provide insights into global carbon cycling and demonstrate the potential of machine learning in sustainability research.

Tech Stack: Python, PyTorch, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
