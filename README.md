# VectorDB - ChromaDB Learning Project

A comprehensive collection of Python scripts demonstrating the implementation and usage of ChromaDB with HNSW (Hierarchical Navigable Small World) indexing for vector similarity search.

## 🚀 Overview

This project serves as a practical introduction to vector databases using ChromaDB, showcasing various operations including:
- Collection creation and configuration
- Document embedding and storage
- Similarity search and querying
- Metadata filtering
- HNSW index optimization

## 📁 Project Structure

```
VectorDB/
├── README.md              # This file
├── hnsw.py               # HNSW configuration demo with pandas documents
├── lab.py                # Complete grocery store similarity search example
├── test.py               # Metadata filtering demonstration
└── venv/                 # Python virtual environment
```

## 🛠️ Installation

### Prerequisites
- Python 3.8 or higher
- Virtual environment (recommended)

### Setup

1. **Clone or download the project**
   ```bash
   # If using git
   git clone <repository-url>
   cd VectorDB
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install chromadb sentence-transformers
   ```

## 📚 Dependencies

- **chromadb**: The core vector database library
- **sentence-transformers**: For generating text embeddings using pre-trained models
- **torch**: Required by sentence-transformers (installed automatically)

## 🏃‍♂️ Running the Examples

### 1. Basic HNSW Configuration (`hnsw.py`)
Demonstrates HNSW index configuration with custom parameters and basic querying.

```bash
python hnsw.py
```

**Features:**
- Custom HNSW parameters (ef_search, ef_construction, max_neighbors)
- Cosine similarity space
- Mixed content (animals and data analysis)

### 2. Complete Grocery Store Example (`lab.py`)
A comprehensive example showing collection creation, data insertion, and similarity search.

```bash
python lab.py
```

**Features:**
- 14 grocery-related documents
- Similarity search with multiple query terms
- Detailed result formatting with scores
- Error handling and logging

### 3. Metadata Filtering (`test.py`)
Shows how to filter documents based on metadata properties.

```bash
python test.py
```

**Features:**
- Document filtering by source
- Multiple document versions
- Metadata-based retrieval

## 🔧 Key Concepts Demonstrated

### HNSW Index Configuration
- **Space**: Cosine similarity for text embeddings
- **ef_search**: Search accuracy vs speed trade-off
- **ef_construction**: Index building quality
- **max_neighbors**: Connection density in the graph

### Embedding Function
- Uses `all-MiniLM-L6-v2` model for balanced performance
- Automatically generates 384-dimensional embeddings
- Suitable for general-purpose text similarity

### Collection Operations
- **Create**: Define collections with custom configurations
- **Add**: Insert documents with metadata and IDs
- **Query**: Perform similarity search with text queries
- **Get**: Retrieve documents with optional filtering

## 📊 Example Outputs

### Similarity Search Results
```python
# Query for "red" and "fresh"
Top 3 similar documents to "red":
 - ID: food_1, Text: "fresh red apples", Score: 0.1234
 - ID: food_13, Text: "golden apple", Score: 0.4567
 - ID: food_14, Text: "red fruit", Score: 0.5678
```

### Metadata Filtering
```python
# Filter by source
{
  'ids': ['id1', 'id5'],
  'documents': ['This is a document about LangChain', 'This is another document about LangChain'],
  'metadatas': [{'source': 'langchain.com', 'version': 0.1}, {'source': 'langchain.com', 'version': 0.5}]
}
```

## 🎯 Use Cases

This project is ideal for learning:
- Vector database fundamentals
- Text similarity search
- Semantic search implementation
- Embedding-based document retrieval
- HNSW index optimization

## 🔍 Advanced Features

### Custom Embedding Models
Replace the default embedding function:
```python
ef = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="your-preferred-model"
)
```

### Distance Metrics
Choose from various distance metrics:
- `cosine`: Cosine similarity (default)
- `l2`: Euclidean distance
- `ip`: Inner product

### Batch Operations
Process multiple documents efficiently:
```python
collection.add(
    documents=large_document_list,
    metadatas=metadata_list,
    ids=id_list
)
```

## 🐛 Troubleshooting

### Common Issues

1. **Memory Issues**: Reduce `ef_construction` for large datasets
2. **Slow Queries**: Adjust `ef_search` parameter
3. **Import Errors**: Ensure all dependencies are installed

### Performance Tips

- Use appropriate batch sizes for large datasets
- Consider persistence for production use
- Monitor memory usage with large collections

## 📖 Learning Resources

- [ChromaDB Documentation](https://docs.trychroma.com/)
- [Sentence Transformers](https://www.sbert.net/)
- [HNSW Algorithm](https://arxiv.org/abs/1603.09320)

## 🤝 Contributing

Feel free to submit issues, feature requests, or pull requests to improve this learning project.

## 📄 License

This project is for educational purposes. Please refer to the licenses of the underlying libraries (ChromaDB, Sentence Transformers) for their specific terms.

---

**Happy Learning!** 🎓

This project provides hands-on experience with vector databases and is perfect for anyone looking to understand modern search and retrieval systems.
