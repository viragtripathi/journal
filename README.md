# Family journal

GitHub Pages builds this Jekyll project under /journal/. To add an essay, put a
YYYY-MM-DD-short-title.md file in _posts with layout, title and author fields in
its YAML front matter. Use the existing post layout. The index orders posts by
date and reads each public byline from the post.

Morphics is a standalone interactive post. Its front matter selects the
featured presentation and the /morphics/ permalink within this journal.
Keep the raw Liquid wrapper around its HTML. Its public downloads are under
morphics/. The homepage navigation and theme come from the portfolio.

Run node _checks/check_morphics.cjs with Python 3.10+ and Node 22+ to compare the
download with the manuscript, reproduce the printed examples and test the
reader and memory experiment. Use node _checks/build_morphics_cover.cjs to
rebuild the image from the interactive renderer. The manuscript reader uses
line numbers for navigation, so check the section boundaries when editing.
