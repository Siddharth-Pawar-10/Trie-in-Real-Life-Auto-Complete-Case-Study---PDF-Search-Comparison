# Trie in Real Life: Auto-Complete Case Study — PDF Search Comparison

A Streamlit application that demonstrates the efficiency of Trie data structures for prefix-based searching compared to traditional linear search methods. This tool analyzes PDF documents and visualizes the performance differences between both approaches.

## Features

- **PDF Upload & Processing**: Upload and search through PDF documents page by page
- **Dual Search Methods**:
  - **Normal Search**: Traditional linear search through all text
  - **Trie Prefix Search**: Optimized prefix-based search using Trie data structure
- **Visual Highlighting**: Color-coded text highlighting showing matches from each search method
  - 🟡 Yellow: Normal Search only
  - 🟢 Light Green: Trie Prefix Search only
  - 🟠 Orange: Both searches
- **Performance Visualization**: Interactive Plotly graphs comparing operations vs. number of words
- **Page Navigation**: Browse through PDF pages with cached results for better performance

## Installation

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Setup

1. Clone or download this repository

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Start the Streamlit application:
```bash
streamlit run app.py
```

2. Open your web browser and navigate to the provided local URL (typically `http://localhost:8501`)

3. **Upload a PDF**: Click on "Upload PDF" and select your PDF file

4. **Enter Search Query**: Type a sentence or phrase to search for in the text input field

5. **Navigate Pages**: Use the page number input to browse different pages of the PDF

6. **Analyze Results**: View the highlighted text and performance comparison graph

## Project Structure

```
.
├── app.py              # Main Streamlit application
├── trie.py             # Trie data structure implementation
├── search_utils.py     # Utility functions for text normalization
├── requirements.txt    # Python dependencies
└── README.md          # This file
```

## How It Works

### Trie Data Structure

The application implements a Trie (prefix tree) for efficient prefix-based searching:

- **TrieNode**: Represents each node in the Trie with children and end-of-word marker
- **AdvancedTrie**: Main Trie class with insert and prefix search methods

### Search Comparison

1. **Normal Search**: 
   - Scans through all words in the page
   - Operations = Total number of words in the page
   - O(n) time complexity

2. **Trie Prefix Search**:
   - Builds a Trie from all words on the page
   - Searches for candidates using prefix matching
   - Operations = Number of candidates + prefix length
   - O(k + m) time complexity (k = prefix length, m = matching words)

### Performance Metrics

The application tracks:
- Number of matches found by each method
- Number of operations performed
- Words per page analyzed
- Comparative visualization across multiple page searches

## Use Cases

- **Algorithm Education**: Demonstrate Trie efficiency for autocomplete systems
- **PDF Text Analysis**: Search and analyze large PDF documents efficiently
- **Performance Benchmarking**: Compare search algorithm performance on real-world data
- **Data Structure Demonstrations**: Visual proof of Trie advantages over linear search

## Technical Details

### Dependencies

- **streamlit**: Web application framework
- **pdfplumber**: PDF text extraction
- **plotly**: Interactive data visualization
- **unicodedata**: Text normalization (standard library)

### Caching

The application uses Streamlit's session state to cache:
- PDF objects for faster page navigation
- Extracted page texts to avoid re-processing
- Performance metrics across searches

## Limitations

- Text extraction quality depends on PDF structure
- Performance benefits of Trie are most visible with larger documents
- Case-insensitive search only
- Requires exact phrase matching for accurate results

## Future Enhancements

- Fuzzy matching for misspelled queries
- Support for multiple file formats (DOCX, TXT)
- Export search results to CSV
- Advanced filtering and search options
- Batch processing of multiple PDFs

## Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

## License

This project is open source and available for educational and commercial use.

## Author

Created as a demonstration of Trie data structures in real-world applications.

## Acknowledgments

- Built with Streamlit
- PDF processing powered by pdfplumber
- Visualizations created with Plotly
