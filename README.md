# Music Prediction ML - Production-Ready System

A production-ready music prediction system with custom ML models. This project implements a complete machine learning pipeline from data acquisition to model deployment.

## 📋 Project Overview

This is **Part 1 of 4** focusing on:
- Project infrastructure setup
- Kaggle dataset acquisition
- Robust data processing pipelines
- Data validation and quality assurance
- Exploratory data analysis

## 🚀 Quick Start

### Prerequisites

- Python 3.9 or higher
- Git
- Kaggle account (for dataset downloads)
- 10GB+ free disk space (for datasets)

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd music-prediction-ml
   ```

2. **Create virtual environment**:
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # Linux/Mac
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Setup Kaggle API**:
   - Go to https://www.kaggle.com/account
   - Create API token (downloads `kaggle.json`)
   - Place in `~/.kaggle/kaggle.json` (Linux/Mac) or `C:\Users\<username>\.kaggle\kaggle.json` (Windows)
   - Or set environment variables (see `.env.example`)

5. **Initialize DVC** (optional, for data versioning):
   ```bash
   dvc init
   ```

## 📁 Project Structure

```
music-prediction-ml/
├── data/
│   ├── raw/              # Original datasets from Kaggle
│   ├── processed/        # Cleaned and processed data
│   └── external/         # Additional data sources
├── notebooks/            # Jupyter notebooks for EDA
├── src/
│   ├── data/            # Data processing modules
│   │   ├── download_data.py
│   │   ├── validate_data.py
│   │   └── preprocessing.py
│   ├── features/        # Feature engineering
│   └── utils/           # Utility functions
│       └── logger.py
├── tests/               # Test files
├── configs/             # Configuration files
│   └── config.yaml
├── logs/                # Application logs
├── .gitignore
├── requirements.txt
├── setup.py
└── README.md
```

## 🔧 Configuration

Edit `configs/config.yaml` to customize:

- **Data paths**: Raw, processed, external data locations
- **Kaggle dataset**: Default dataset to download
- **Preprocessing**: Missing value strategy, encoding methods, scaling
- **Validation**: Data quality thresholds
- **Logging**: Log levels and file paths

## 📊 Data Acquisition

### Download Dataset from Kaggle

```python
from src.data.download_data import download_kaggle_dataset

# Download dataset from Kaggle
download_kaggle_dataset(
    dataset_name="username/dataset-name",
    output_path="data/raw",
    unzip=True
)
```

### List Available Datasets

```python
from src.data.download_data import list_dataset_files

files = list_dataset_files("username/dataset-name")
print(files)
```

### Note on Music Datasets

Music datasets should be downloaded manually and placed in the appropriate directories.

## 🔍 Data Exploration

1. **Start Jupyter**:
   ```bash
   jupyter notebook
   ```

2. **Open EDA notebook**:
   - Navigate to `notebooks/01_data_exploration.ipynb`
   - Run all cells to perform comprehensive EDA

The notebook includes:
- Data loading and inspection
- Missing value analysis
- Descriptive statistics
- Distribution plots
- Correlation analysis
- Outlier detection
- Data validation

## ✅ Data Validation

```python
from src.data.validate_data import validate_data, generate_quality_report
import pandas as pd

df = pd.read_csv("data/raw/dataset.csv")

# Validate data
results = validate_data(
    df,
    required_columns=['id', 'title', 'artist'],
    check_duplicates=True,
    check_missing=True,
    check_outliers=True
)

# Generate quality report
report_path = generate_quality_report(df, validation_results=results)
```

## 🔄 Data Preprocessing

```python
from src.data.preprocessing import PreprocessingPipeline

# Initialize pipeline
pipeline = PreprocessingPipeline(config_path="configs/config.yaml")

# Run full preprocessing
train_df, val_df, test_df = pipeline.run_full_pipeline(
    df,
    target_column='target',
    date_columns=['release_date'],
    save_artifacts=True
)
```

### Preprocessing Steps

1. **Missing Value Handling**: Mean/median imputation, forward fill, or drop
2. **Categorical Encoding**: One-hot or label encoding
3. **Feature Scaling**: StandardScaler or MinMaxScaler
4. **Temporal Features**: Extract year, month, day, etc. from dates
5. **Skewed Distribution Handling**: Log transformation
6. **Train/Val/Test Split**: Stratified split (70/10/20)

## 🧪 Testing

Run all tests:
```bash
pytest
```

Run with coverage:
```bash
pytest --cov=src --cov-report=html
```

Run specific test file:
```bash
pytest tests/test_preprocessing.py
```

## 📝 Logging

Logs are automatically saved to `logs/app.log`:

```python
from src.utils.logger import get_logger

logger = get_logger('my_module')
logger.info("Processing data...")
logger.warning("Missing values detected")
logger.error("Failed to load dataset")
```

## 🔄 Data Version Control (DVC)

Initialize DVC:
```bash
dvc init
```

Add data to tracking:
```bash
dvc add data/raw/
git add data/raw.dvc .gitignore
git commit -m "Add raw data"
```

Push to remote:
```bash
dvc remote add -d storage /path/to/storage
dvc push
```

## 📋 Part 1 Deliverables Checklist

- [x] Project structure created with all folders
- [x] Virtual environment setup with requirements.txt
- [x] Git repository initialized with .gitignore
- [x] Kaggle API configured and tested
- [x] Dataset download script implemented
- [x] EDA notebook template created
- [x] Data validation pipeline implemented
- [x] Preprocessing pipeline working end-to-end
- [x] DVC initialized for data versioning
- [x] Logging system operational
- [x] Unit tests written and passing
- [x] README.md with setup instructions

## 🐛 Troubleshooting

### Kaggle API Issues

- **Authentication Error**: Ensure `kaggle.json` is in correct location
- **Permission Denied**: Run `chmod 600 ~/.kaggle/kaggle.json` (Linux/Mac)
- **Dataset Not Found**: Verify dataset name format: `username/dataset-name`

### Import Errors

- Ensure virtual environment is activated
- Install dependencies: `pip install -r requirements.txt`
- Add project root to PYTHONPATH if needed

### Memory Issues

- Process data in chunks for large datasets
- Use `dtype` optimization when loading CSVs
- Consider using Dask for out-of-core processing

## 📚 Next Steps (Part 2-4)

- **Part 2**: Feature Engineering & Model Development
- **Part 3**: Model Training & Evaluation
- **Part 4**: Model Deployment & Production

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Kaggle for providing datasets
- Open source ML community
- Contributors and maintainers

---

**Version**: 0.1.0  
**Last Updated**: 2026-01-02

