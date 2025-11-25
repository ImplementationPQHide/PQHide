# PQHIDE - Post-Quantum Hiding Implementation

A Python implementation of a steganographic system using Quasi-Cyclic Moderate Density Parity Check (QC-MDPC) codes for post-quantum secure data hiding.

## Project Structure

| File | Description |
|------|-------------|
| `LinearCode.py` | Base linear code implementation with encoding/decoding methods |
| `QC_MDPC.ipynb` | Main implementation notebook for Quasi-Cyclic MDPC codes |
| `Robustness_PQhide.ipynb` | Robustness evaluation and testing notebook |
| `utils.py` | Utility functions (Gauss-Jordan elimination, bit-flipping algorithm) |
| `README.md` | Project documentation and usage instructions |

## Overview

PQHIDE implements a steganographic system that hides secret messages within file system structures using QC-MDPC codes for error correction. The system leverages the post-quantum security properties of QC-MDPC codes to ensure robust message transmission.

### Key Features

- **QC-MDPC Code Implementation**: Quasi-cyclic moderate density parity check codes
- **Error Correction**: Bit-flipping decoding algorithm
- **Steganographic Hiding**: Message concealment in file system metadata
- **Post-Quantum Security**: Resistance against quantum computing attacks
- **Robustness Evaluation**: Comprehensive testing framework

## Dependencies

- Python 3.9+
- NumPy
- Google Colab (for notebook execution)

## Installation

1. Download the PQHIDE implementation ZIP file
2. Extract and rename the folder to `PQHIDE` if necessary
3. Upload the folder to your Google Drive
4. Open the notebooks in Google Colaboratory

## Usage

### Basic Example

# Initialize QC-MDPC code
n = 8      # Code length
p = 4      # Circulant size  
w = 5      # Code weight
errors_num = 2  # Correctable errors

qc_mdpc = QC_MDPC.from_params(n, p, w)

# Encode a message
word = np.random.randint(2, size=qc_mdpc.getG().shape[0])
encoded = qc_mdpc.encode(word)

# Simulate transmission errors
e = [1 for _ in range(errors_num)] + [0 for _ in range(n - errors_num)]
e = np.array(e, dtype=int)
np.random.shuffle(e)

corrupted = (encoded + e) % 2

# Decode the message
decoded = qc_mdpc.decode(np.copy(corrupted))
decoded_message = qc_mdpc.get_message(decoded)


### Steganographic Hiding Process

1. **Encoding**: Convert secret message to codeword using QC-MDPC encoding
2. **Hiding**: Embed bits in file system structure by modifying folder contents
3. **Extraction**: Detect changes through hash comparisons
4. **Decoding**: Recover original message using error correction

### File System Integration

The system uses folder structures to hide information:

- Each bit is represented by a folder
- Bit value '1' triggers modification of folder contents
- Hash comparisons detect changes during extraction
- Empty folders are initialized with `file.txt` files

## Code Components

### LinearCode Base Class

- `encode(word)`: Encode messages using generator matrix
- `decode(codeword)`: Decode with bit-flipping algorithm  
- `syndrome(codeword)`: Calculate syndrome for error detection
- `guess_code_max_error()`: Estimate maximum correctable errors

### QC-MDPC Implementation

- `from_params(n, p, w)`: Construct code from parameters
- Circulant matrix generation for quasi-cyclic structure
- Gaussian Jordan elimination for matrix operations
- Inverse block computation for efficient encoding

### Utilities

- `gaussjordan()`: Matrix reduction to row echelon form
- `bit_flipping()`: Iterative decoding algorithm
- Hash-based change detection for steganography

## Security Parameters

The implementation supports BIKE-3 parameters for different security levels:

- **Level 1**: n=22054, p=11027, w=134, t=154
- Custom parameters can be configured as needed

## Performance Evaluation

The system includes comprehensive performance analysis:

- Execution time measurement for encoding/decoding
- Throughput calculation
- Robustness testing against random bit modifications
- Success rate statistics over multiple iterations

## Robustness Testing

The robustness evaluation tests the system's ability to withstand:

- Random bit flips (up to 2% of codeword length)
- Multiple transmission attempts
- Statistical analysis of success rates

## Applications

- Secure covert communication
- Digital watermarking
- Data integrity protection
- Post-quantum cryptography research

## Limitations

- Requires file system access for steganographic hiding
- Performance depends on code parameters
- Limited by bit-flipping decoder capabilities for high error rates

## Future Work

- Integration with other post-quantum cryptographic primitives
- Improved decoding algorithms
- Enhanced steganographic techniques
- Performance optimization for larger parameters

## Citation

If you use this implementation in your research, please reference the corresponding theoretical work on QC-MDPC codes and their applications in post-quantum cryptography.

## License

This project is intended for research and educational purposes.

This README provides a comprehensive overview of the PQHIDE project, covering its implementation, usage, and theoretical foundations while maintaining the technical details from the provided code files.