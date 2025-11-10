# Vibe Matcher - Fashion Recommendation System

## Overview
A prototype fashion recommendation system that matches user vibe queries to fashion products using semantic similarity. This system uses TF-IDF vectorization and SVD decomposition to create product embeddings, then employs cosine similarity to find top matches for vibe-based queries.

## Features
- Semantic matching of vibe queries to fashion products
- TF-IDF + SVD embedding model with fallback capabilities
- Cosine similarity-based recommendation engine
- Performance evaluation with latency metrics
- Scalable architecture ready for production deployment

## Technical Stack
- **Python**: Core implementation
- **Pandas**: Data manipulation
- **Scikit-learn**: TF-IDF, SVD, cosine similarity
- **NumPy**: Numerical computations
- **Matplotlib**: Performance visualization
- **Tqdm**: Progress tracking

## Architecture
1. **Data Layer**: Fashion product dataset with descriptions and vibe tags
2. **Embedding Layer**: TF-IDF vectorization with SVD dimensionality reduction
3. **Matching Engine**: Cosine similarity computation
4. **Evaluation Layer**: Performance metrics and latency tracking

## Key Components
- `EmbeddingModel`: Class-based embedding system with fallback capabilities
- `top_k_matches`: Cosine similarity search function
- `pretty_results`: Formatted output display
- Performance evaluation loop with metrics logging

## Usage
1. Prepare fashion product dataset with descriptions and vibe tags
2. Initialize embedding model with corpus
3. Query with vibe descriptions (e.g., "energetic urban chic")
4. Retrieve top-3 matching products with similarity scores

## Evaluation Results
- Query latency measurement for performance monitoring
- Similarity score tracking for accuracy assessment
- Multi-query testing with comprehensive output

## Future Enhancements
- Integration with vector databases (Pinecone/Weaviate)
- Image embedding support for visual matching
- User profile-based personalization
- Explainable AI for match rationale
- Query expansion for slang and fuzzy terms

## Author
**Mihir Ughade**  
Business Analyst & Data Scientist  
MBA Student, Manipal University Jaipur  
MLOps Enthusiast

## License
This project is created for demonstration purposes as part of the Nexora recruitment process.
