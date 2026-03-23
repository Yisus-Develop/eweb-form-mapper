# EWEB Form Mapper & Extractor

[![WordPress](https://img.shields.io/badge/WordPress-6.0%2B-blue.svg)](https://wordpress.org/)
[![PHP](https://img.shields.io/badge/PHP-8.1%2B-8892bf.svg)](https://www.php.net/)
[![License](https://img.shields.io/badge/License-GPLv2%2B-orange.svg)](https://www.gnu.org/licenses/gpl-2.0.html)

Advanced Audit and Structure Extraction tool for **Contact Form 7**. This plugin allows developers to scan, validate, and export form mappings to ensure seamless integration with CRMs like Monday.com. Part of the **EWEB Plugin Suite**.

## 🚀 Key Features

- **Form Structure Scan:** Deep analysis of Contact Form 7 configurations to identify all active fields.
- **Mapping Validator:** Automatically checks if fields match recognized CRM standards (Monday.com integration-ready).
- **JSON/CSV Export:** Download complete form structures for external documentation or API mapping.
- **Live Audit Dashboard:** Visual report of mapped vs. unmapped fields directly in the WordPress admin.
- **Developer Ready:** Lightweight and optimized for technical audits during site migrations or CRM setups.

## 🏗️ Technical Architecture

- **`cf7_get_all_forms_data()`**: High-performance scanner using regex to parse CF7 form tags.
- **`cf7_extractor_handle_download()`**: Secure download handler for multi-format exports.
- **Zero-Bload UI:** Integrated into the WordPress 'Tools' menu for a clean admin experience.

## 🛠️ Installation

1. Upload the `eweb-form-mapper` folder to the `/wp-content/plugins/` directory.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Go to **Tools > CF7 Extractor** to start your first audit.

## 🔄 Updates

Supports automatic updates directly from GitHub. Repository slug: `Yisus-Develop/eweb-form-mapper`.

---
Developed by **Yisus Develop**
[enlaweb.co](https://enlaweb.co/)
