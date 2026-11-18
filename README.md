# Order of precedence across 46 jurisdictions

[Open the workbook](precedence-tables.xlsx) to compare the 46 jurisdictions on the ten proposed classes. Each value is a rank or group in a named source. In the main worksheet, select a country name to open its research PDF with the office register and publisher links. Each class cell has a note with the offices, conditions or reason for a missing rank. The research cutoff is 17 November 2026. The # column keeps the photographed roster’s two rows labelled 1, Argentina and Australia. To join the main table to another worksheet or CSV, use State and change the footnoted display name `Argentina*` to `Argentina`. The other 45 names already match.

The main table supports 180 of 460 jurisdiction–class cells. Restricting the evidence to national protocol supports 152. When the source, occasion and director’s own rank are known but the title is missing, 87 cells retain a position under the strictest office test. [Coverage by class](coverage-by-class.csv) · [Group numbers with direct evidence](single-class-groups.csv)

| If you need | Open |
| --- | --- |
| Andrew’s anchors, the proposed lower classes, the complete table, country notes, changes and open questions | [Full report, A–G](research-report.md) |
| The 46-row main table as text-valued data | [Main CSV](main-table.csv) |
| Each country’s documents, original publisher links and local editions | [Country archive](countries/README.md) |
| Which local files cover each selected order, and which other office lists are printed | [Document coverage by country](archive-depth.csv) |
| What is held for each cited publication, which main or alternative table uses it, and what the public reader could retrieve | [Source completeness](source-completeness.csv) · [URL opening checks](reviews/07-public-reader-checks.csv) |
| The issuer, version, access date, official status and language of each source | [Sources CSV](sources.csv) |
| Local source files, the original URL and a checksum for the local copy | [Document files](document-files.csv) |
| The office at each observed rank, its disposition and any conditions for scoring a biography | [Rank-by-rank audit](audit/rank-decisions.csv) |
| The reason for each of the 460 main cells, and how many jurisdictions support each class | [Cell decisions](cell-status.csv) · [Coverage by class](coverage-by-class.csv) |
| National or central protocol with local, branch and cabinet-only orders removed or replaced | [National protocol panel](national-protocol-panel.csv) |
| Which main assignments survive when each registered rank must come from a state publisher | [State-published panel](state-published-panel.csv) |
| The effect of removing a rank shared by offices with different documented power classes | [Mixed-rank sensitivity](mixed-rank-sensitivity.csv) · [Rank-level rulings](reviews/06-native-group-rulings.csv) |
| A conservative comparison when the source, occasion and the director's own rank are known but the title is unavailable | [Single-class groups](single-class-groups.csv) |
| Class 8 when the study requires a parliamentary electoral mandate and the director’s route into office is unknown | [Parliamentary-ballot comparison](parliamentary-ballot-panel.csv) · [Electoral routes by chamber](reviews/06-c8-accession.csv) |
| Different event types, sources or choices about contested classes | [Alternative tables](mapping-options.csv) · [Contingency rules](method-and-contingencies.md) |
| Whether a director’s exact former title can be scored, including mixed source groups | [Office-specific matches](role-specific-options.csv) |
| How chamber responses and competing sources compare with each country’s selected population | [Country calibration](country-calibration.csv) |
| What each of the ten reviewers checked and which interpretation was retained | [Reviewers and disagreements](reviews/README.md) · [460 country reviews](peer-review-matrix.csv) · [Country decisions and alternatives](decision-log.csv) |

**Reading a dash.** A dash can mean that an office has no place in this source, that two chambers share one position, or that a printed rank mixes offices with materially different powers. The cell decisions and office register give the country-specific explanation. The published class measures the director’s former office at the time it was exercised. A later invitation under a former-officeholder’s courtesy title measures something different.

**Using an individual title.** In the office-specific matches, start with the person's jurisdiction, exact title and dates. Check the event and the source locator. Use the disposition and numeric-use columns together. A historical alternative needs a service date in that edition, and a relative-only observation supplies no absolute number. Some rows preserve an earlier rejected proposal so its disposition can be audited.

**Local documents.** Each country folder includes a searchable research PDF with its selected order, edition and standing at the cutoff, class decisions, alternatives, and source bibliography. Where a second event or publication has a separate office register, the PDF identifies the population and prints the documented rows with their own source locators. The country inventory records the extent of the selected order. The source inventory identifies the text, translation, office index or shorter note held for each publication and links to the publisher or access host. The archive holds no publisher-issued PDF binaries. Checksums identify the local editions. [PDF read-back checks](audit/printable-editions.csv)

The source bibliography also links a verified alternate address when one was used to retrieve a publication. The public-reader audit records which addresses returned text directly, which required an index or another host, and which yielded only a catalogue, redirect or terms page. [Archive findings and access limits](reviews/07-final-source-audit.txt)

**Reproduction.** The country dossiers and review registers are the inputs. The Python entry point `tools/rebuild.py` regenerates the CSVs, report, source indexes, printable editions and workbook, then checks class order and native ranks. Printable PDF regeneration uses macOS CoreText, CoreGraphics and PDFKit through Swift. Workbook generation uses openpyxl. The `--final` mode also requires the departure log and complete audit coverage. [Independent validation](audit/summary.md).

For a director with a known office, the [office comparison](reviews/06-office-frontier.csv) shows how many classes could be represented together within the same source and occasion. Its [tied combinations](reviews/06-office-frontier-witnesses.csv) preserve the other equally complete choices.
