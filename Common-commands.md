Merge two files to one (line by line):  
paste full_text_BW sort_uniq_full_text > full_text_org_BW
 
Find which lines are part of file1 and aren't part of file2:
 comm -23 sort_text sort_lexicon > diff_text_lexicon
 awk How to remove lines from the text file containing specific chars:
  awk ' !/-/,!/+/ ' diff_text_lexicon > diff_text_lexicon_real_words
Next step is to take all words that are not part of the lexicon (318 out of 342 include phonemes that are part of the lexicon) and manually add them to our lexicon.
Create a lexicon with transcript in BW:
Copy first column:
awk '{print $1}' lexicon_copy_BW.txt > lexicon_BW.txt
awk -f Lexicon_2_BW.awk lexicon_BW_with_tildas_sort.txt > lexicon_full_BW.txt

awk "BEGIN { while ((getline < \"lev_BW.dict\")>0) lex[\$1] = 1} { if (! (\$1 in lex)) print \$0 }" full_text_org_BW > full_text_org_BW_oov
Show what jobs are running on our servers:
qstat -u "*" –f
Go over a file (text) – for each sentence print second word and above and then: sort and exclude non-uniq words:
awk '{for (i=2; i<=NF; i++) print $i}' text_org_tr_dev | sort -u > words_tr_dev
with frequency:
awk '{for (i=2; i<=NF; i++) print $i}' text_org_tr_dev | sort | uniq -c > words_tr_dev_count
Copy file1 to file 2 line per line (make 1 column from file 1 and second column from file2)
Paste words_tr_dev words_tr_dev.BW > full_words_tr_dev

### Get OOV words:
awk "BEGIN { while ((getline < \"lev_BW.dict\")>0) lex[\$1] = 1} { if (! (\$2 in lex)) print \$0 }" full_words_tr_dev > full_words_tr_dev_oov

### Filter all words that contain "-" or "+" or …
cat full_words | grep  -v "(" | grep -v ")" | grep -v "-" | grep -v "_" | grep -v "+" | grep -v "\""  > full_words_filt

### Filter only words that have A-Z as part of their first expression:
gawk '$1~/[a-zA-Z0-9]/{next}{print}' full_words_tr_dev_oov_filt > full_words_tr_dev_oov_filt2

### If a word is not part of the lexicon (dict) move it to temp
awk "BEGIN { while ((getline < \"old_Final_LDC2007S01_02_LDC2006S29_RATS17_V3.dict.mapped\")>0) lex[\$1] = 1} { if (! (\$1 in lex)) print \$0 }" full_words_tr_dev_oov_filt2 > temp

### Create a list off all phonemes and their frequencies:
grep -o . words_list_filt_BW | sort | uniq -c > phon_list  

