# TradingView Data Downloader

## Setup (Another PC)

1. Clone the repository:

```bash
git clone https://github.com/Harintic/TV_TKin_Downloader.git
cd "Data downloader"
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
. .venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the app:

```bash
./run_gui.sh
# or
python gui.py
```

## Notes

- `tvdatafeed/` is included in this repo as a normal project folder.
- No submodule initialization is required.
