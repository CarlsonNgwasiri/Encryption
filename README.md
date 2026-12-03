# Python File and Text Encryption Examples

Small Python examples for generating a key and encrypting or decrypting text and files. The repository includes scripts for text encryption/decryption, file encryption/decryption, and a sample spreadsheet used to demonstrate the workflow.

## Scripts

- `gen_passkey.py` — generate a key for the example workflow
- `text_encryption.py` and `text_decryption.py` — text examples
- `file_encrypt.py` and `file_decrypt.py` — file examples

## Run

Use Python 3 and install the encryption package imported by the scripts. Run commands from the repository root and review each script's input and output paths before executing it.

> **Security:** This repository is an educational example, not a production security tool. A key stored alongside encrypted data does not protect that data. Do not reuse the committed sample key for real information; if it has ever protected real data, replace it and assess whether the data needs re-encryption. Use a maintained cryptographic library and a secure key-management process for real applications.
