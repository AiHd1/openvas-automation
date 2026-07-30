# OpenVAS Automation Tool

This tool automates vulnerability scanning using OpenVAS (now known as Greenbone Vulnerability Manager, GVM). It allows you to schedule scans, retrieve results, and parse them for analysis.

## Requirements

- Python 3.8+
- `gvm-tools` Python package
- Access to a Greenbone Vulnerability Manager instance

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-repo/openvas-automation.git
   cd openvas-automation
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Schedule a Scan

To schedule a scan, use the following command:
```bash
python main.py schedule --target <target-ip> --config <config-name>
```

### Retrieve Scan Results

To retrieve results from a scan, use:
```bash
python main.py results --scan-id <scan-id>
```

### Example