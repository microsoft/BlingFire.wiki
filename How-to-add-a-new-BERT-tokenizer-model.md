We assume the Bling Fire tools are already compiled and the PATH is set. 

1. Create a new directory under ldbsrc

`
cd ldbsrc
mkdir bert_chinese
`

2. Copy content of an existing model similar to yours into the new directory:

`cp bert_base_tok/* bert_chinese`

3. Modify options.small to use new output name for your bin file:

`OUTPUT = bert_chinese.bin`

<pre>
#
# Compilation options
#

OUTPUT = bert_chinese.bin

USE_CHARMAP = 1

opt_build_wbd = --dict-root=. --full-unicode

opt_pack_wbd_fsa = --alg=triv --type=moore-dfa --remap-iws --use-iwia
opt_pack_wbd_mmap = --alg=triv --type=mmap
opt_pack_charmap = --alg=fixed --type=mmap --imp-mmap

# USE_TEST_WTBT_DICT = 1

resources = \
<------>$(tmpdir)/wbd.fsa.$(mode).dump \
<------>$(tmpdir)/wbd.mmap.$(mode).dump \
<------>$(tmpdir)/charmap.mmap.$(mode).dump \
</pre>

4. If you don't want to use character normalization such as case folding and accent removal, then you need to remove the charmap.utf8 compilation from options.small file and ldb.conf.small:
## options.small
<pre>
#
# Compilation options
#

OUTPUT = bert_chinese_no_normalization.bin

opt_build_wbd = --dict-root=. --full-unicode

opt_pack_wbd_fsa = --alg=triv --type=moore-dfa --remap-iws --use-iwia
opt_pack_wbd_mmap = --alg=triv --type=mmap

resources = \
<------>$(tmpdir)/wbd.fsa.$(mode).dump \
<------>$(tmpdir)/wbd.mmap.$(mode).dump \
</pre>

## ldb.conf.small
<pre>
[wbd]
max-depth 4
xword 2
seg 3
ignore 4
fsm 1
multi-map-mode triv-dump
multi-map 2
# charmap 3
</pre>
