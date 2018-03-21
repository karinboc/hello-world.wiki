### Folders: 	
        egs – dataset-specific recipes
 	The ‘egs’ folder
 	cmd.sh and path.sh files
 	Data folders
 	‘scp’ and ‘ark’ files
 	Data definition files: segments, spk2utt, utt2spk..
 	‘local’ scripts folder
 	‘exp’ – where the output goes
 	Work folders – data: language and audio content
### Language Model
 	Model the statistics of the occurrence of words in the language
 	n-gram:	Frequency of a sequence of n words:
	Unigram – frequency of each word – P(W)
	Bi-gram – frequency of pairs of words - P(Wi|Wi-1)
	Smoothed
	Sequences not seen in training data are given small non-zero probability
### Train data
	Textual database
	Content should match the expected audio
### Lexicon – define the vocabulary
	Usually up to 50-60k words
 ### The decoding graph
	Combines together the acoustic model, the lexicon, the language model, into one search graph (HCLG.fst)
	H: mapping from PDFs to context labels
	C: mapping from context labels to phones
	L: mapping from phones to words
	G: grammar (language model)
	This is done once for the combination and can be used repeatedly (until one of it’s components needs to be replaced..)
## Decoding
### Data preparation
−	Feature extraction
 	Pass 1 – triphone decoding and transform calculation
−	Feature and speaker transforms
−	Not always required
 	Pass 2 – DNN/SGMM
### Best models – best results, require the transforms calculated above
### The effect of scaling
 	Balancing the language-model and the acoustic-model
 	Decoding result is a lattice of words
 	Extracting the most probable sentence from it is done with a specific lm-scale factor
	Usually we do this for several different numbers (e.g. 5-25), and check which one gives the best result on a small separate set of audio samples. We then apply the winning factor on subsequent tests
## Common terms  	
        ASR – Automatic Speech Recognition 
 	SD – Speaker Dependent
 	SI – Speaker Independent
 	KWS - Keywords Spotting
 	LVCSR – Large Vocabulary Continuous Speech Recognition 
 	GID – Gender Identification
 	AID – Age Identification
 	SID – Speaker Identification
 	SV – Speaker Verification
 	SH – Speaker Hunting
 	Voice Analytics
 	IVR – Interactive Voice Recognition
 	G2P – Graphemes to Phonemes
 	GMM – Gaussian Mixture Models
 	HMM – Hidden Markov Models
 	DNN – Deep Neural Network
 	segment = utterance
