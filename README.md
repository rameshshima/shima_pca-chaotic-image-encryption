pca-chaotic-image-encryption/
├── README.md                  # Installation, dataset instructions, and run commands
├── LICENSE                    # MIT License (specifies reuse conditions)
├── requirements.txt           # Exact Python 3.10.15 package versions
├── config.py                  # 256-bit hex master key, chaotic params, PCA & transient settings
├── src/
│   ├── pca_features.py        # Patch extraction, normalization, and PCA descriptor extraction
│   ├── chaotic_map.py         # Logistic/chaotic sequence generation and transient removal
│   ├── encrypt.py             # Complete encryption pipeline + encrypted header packaging
│   └── decrypt.py             # Header recovery, parameter regeneration, and decryption
├── scripts/
│   ├── run_security_tests.py  # Reproduces entropy, NPCR, UACI, correlation, histogram, RFF/CFF
│   ├── run_cpa_kpa_tests.py   # Reproduces zero, white, constant, checkerboard, gradient tests
│   └── run_runtime_bench.py   # Reproduces stage-wise execution time table
└── data/
    └── DATASET_SOURCES.md     # Permitted sources (e.g., USC-SIPI) & 256x256 resize instructions
