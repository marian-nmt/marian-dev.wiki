|S2S Parameter|Value|Nematus Parameter|Explanation|
|-------------|-----|-----------------|-----------|
|dim-vocabs | \<list> | n_words_src n_words | Maximum items in vocabulary ordered by rank
|dim-emb    | int     | dim_word | Size of embedding vector
|dim-rnn    | int     | dim      | Size of rnn hidden state
|enc-type   | str     | | Type of encoder RNN : bidirectional, bi-unidirectional, alternating (s2s)
|enc-cell   | str     | encoder | Type of RNN cell: gru, lstm, tanh (s2s)
|enc-cell-depth |     | | Number of tansitional cells in encoder layers (s2s)
|enc-depth |       | enc_depth | Number of encoder layers (s2s)
|dec-cell |           | | Type of RNN cell: gru, lstm, tanh (s2s)
|dec-cell-base-depth | | |Number of tansitional cells in first decoder layer (s2s)
|dec-cell-high-depth | | | Number of tansitional cells in next decoder layers (s2s)
|dec-depth |         | |Number of decoder layers (s2s)
|skip  | |                |           Use skip connections (s2s)
|layer-normalization | | |Enable layer normalization
|best-deep | | |Use WMT-2017-style deep configuration (s2s)|
|special-vocab | |              |  Model-specific special vocabulary ids
|tied-embeddings   | |          |    Tie target embeddings and output embeddings in output layer
|tied-embeddings-src  | |      |      Tie source and target embeddings
|tied-embeddings-all      | | |       Tie all embedding layers and output layer
