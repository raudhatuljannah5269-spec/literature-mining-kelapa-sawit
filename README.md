
# Literature Mining Kelapa Sawit

## Deskripsi

Proyek ini merupakan implementasi *Literature Mining* berbasis Transformer untuk mengekstraksi pengetahuan dari artikel ilmiah terkait kelapa sawit (*Elaeis guineensis*). Penelitian ini berfokus pada identifikasi entitas gen, spesies, dan fungsi biologis serta ekstraksi relasi antara gen dan fungsi biologis dari literatur ilmiah.

Data penelitian diperoleh dari artikel ilmiah yang tersedia pada basis data PubMed. Pemrosesan teks dilakukan menggunakan pendekatan *Natural Language Processing* (NLP), model Transformer, dan *Large Language Model* (LLM).

## Tujuan Penelitian

1. Mengidentifikasi entitas gen dan spesies dari artikel ilmiah terkait kelapa sawit.
2. Mengidentifikasi fungsi biologis yang berkaitan dengan gen.
3. Mengekstraksi relasi antara gen dan fungsi biologis dari artikel ilmiah.

## Metodologi

Penelitian ini terdiri dari beberapa tahapan utama:

### 1. Data Collection
Pengumpulan artikel ilmiah dari PubMed menggunakan Biopython dan Entrez API. Data yang dikumpulkan meliputi PMID, judul, abstrak, tahun publikasi, nama jurnal, DOI, dan informasi pendukung lainnya.

### 2. Data Preprocessing
Melakukan pembersihan teks, penghapusan data duplikat, penghapusan artikel tanpa abstrak, serta penyaringan artikel berdasarkan kata kunci yang relevan dengan penelitian gen dan fungsi biologis.

### 3. Named Entity Recognition (NER)
Identifikasi entitas dilakukan dengan membandingkan tiga pendekatan:

- **BioBERT**: Model BioBERT yang di-*fine-tuning* menggunakan dataset BC2GM untuk identifikasi entitas gen.
- **PubMedBERT**: Model PubMedBERT yang di-*fine-tuning* menggunakan dataset BC2GM untuk identifikasi entitas gen.
- **PubTator3**: Layanan anotasi teks biomedis dari NCBI untuk identifikasi entitas gen dan spesies.

Identifikasi spesies pada BioBERT dan PubMedBERT dilakukan menggunakan model OpenMed-NER-SpeciesDetect-BioClinical-108M.

### 4. Semantic Similarity
Menghitung kemiripan semantik antara entitas gen dan fungsi biologis menggunakan *cosine similarity*. Tahap ini digunakan untuk menyaring pasangan gen dan fungsi biologis yang berpotensi memiliki relasi.

### 5. Species Weighting
Memberikan bobot berdasarkan informasi spesies yang ditemukan dalam artikel untuk memprioritaskan pasangan entitas yang berkaitan dengan kelapa sawit.

### 6. Relation Extraction
Menggunakan Qwen2.5-7B-Instruct untuk mengidentifikasi apakah pasangan gen dan fungsi biologis memiliki relasi berdasarkan konteks artikel ilmiah.

## Teknologi dan Tools

- Python
- Jupyter Notebook
- Google Colab
- Biopython
- PubMed / NCBI Entrez API
- BioBERT
- PubMedBERT
- PubTator3
- OpenMed-NER-SpeciesDetect-BioClinical-108M
- Sentence Transformers
- Qwen2.5-7B-Instruct
- Hugging Face Transformers
- PyTorch

## Struktur Repository

```text
literature-mining-kelapa-sawit/
│
├── representasi_semantik+cosine+relation_extraction.ipynb
│
└── README.md
```

## Sumber Data

Data penelitian bersumber dari artikel ilmiah yang tersedia pada:

- [PubMed - NCBI](https://pubmed.ncbi.nlm.nih.gov/)
- [NCBI Entrez API](https://www.ncbi.nlm.nih.gov/books/NBK25501/)

## Luaran Penelitian

Hasil yang diharapkan dari proyek ini meliputi:

- Hasil identifikasi entitas gen dan spesies.
- Hasil identifikasi fungsi biologis.
- Hasil pengukuran kemiripan semantik antara gen dan fungsi biologis.
- Hasil ekstraksi relasi gen dan fungsi biologis.

## Penulis

Proyek ini dikembangkan sebagai bagian dari penelitian tugas akhir (skripsi) mengenai penerapan *Literature Mining* berbasis Transformer untuk ekstraksi pengetahuan pada riset kelapa sawit.
