# Optional upstream sources

The public `paper-writing` repository does not duplicate the five upstream clones. The condensed guidance and prompts work without them. Fetch the originals only when you need full source text or figure examples.

From this directory, run:

```bash
git clone https://github.com/zlab-princeton-internal/writing-guide.git
git -C writing-guide checkout 95d019a57a179863b2d7b37c40f70fb9106a6196

git clone https://github.com/zlab-princeton-internal/figure-guide.git
git -C figure-guide checkout 012037c4b6a6b994c1cdc8f5ee37774b8b76a2c7

git clone https://github.com/zlab-princeton-internal/ai-paper-checking.git
git -C ai-paper-checking checkout df002c96aae0060fd5bcb0fdebb8c1e746394270

git clone https://github.com/zlab-princeton-internal/peer-review.git
git -C peer-review checkout 2faa418c363eb3e59cc9885a7d0342a699b0a337

git clone https://github.com/zlab-princeton-internal/paper-rating.git
git -C paper-rating checkout 203ac9685ab590820acb851c3b763feb8a3c0ea7
```

These nested clones are ignored by the parent repository. See `../NOTICE.md` for attribution, licenses, and a description of the modifications.
