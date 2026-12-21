# Roblib LAC

`roblib_lac` adds **LAC (View Mapping)** (`lac_rdf`) to REST OAI-PMH.
It exports Islandora thesis metadata for Library and Archives Canada using
the OAI-PMH metadata prefix `thesis`.

## Installation

1. Place this directory at `web/modules/custom/roblib_lac` in a Drupal 10 or 11 project.
2. Ensure Islandora and REST OAI-PMH are available. The bundled View also
   depends on Search API, Controlled Access Terms, Text, the
   `default_solr_index` index and site-specific node fields. Check the
   `dependencies` section of `config/install/views.view.oai_pmh_lac_item_data.yml`
   before enabling the module. If your index or fields differ, adapt the
   View and its dependencies first.
3. From the project root, run the following commands.

```sh
vendor/bin/drush en roblib_lac -y
vendor/bin/drush cr
```

## Configure the mapping

Open the REST OAI-PMH settings form. Under **LAC View**, enter the machine
names below and save. The module leaves these inputs blank on a new setup.

| Setting | Bundled value |
| --- | --- |
| View Machine Name | `oai_pmh_lac_item_data` |
| View Display Name | `page_1` |

Check the saved values with `drush cget rest_oai_pmh.settings lac_view`.
The bundled page display has no Views access restriction. Review access to
its `lac_info/%node%` path and the indexed fields before deployment.

## Verify a record

Preview **OAI-PMH LAC Item Data** in Views with the numeric ID of an indexed
thesis as the first contextual argument. Check for one row with populated
fields. Then test the repository using its endpoint and a real OAI identifier
from ListIdentifiers.

```sh
endpoint='https://example.org/oai/request'
curl -sS -G "$endpoint" --data-urlencode 'verb=ListMetadataFormats'
curl -sS -G "$endpoint" --data-urlencode 'verb=GetRecord' \
  --data-urlencode 'metadataPrefix=thesis' \
  --data-urlencode 'identifier=oai:example.org:node-123'
```

Look for `thesis` in the formats and compare the returned title, creators
and date with the View preview. If the mapping returns empty metadata,
check the Drupal log channel `lac` for View configuration or display access
warnings. A query with no populated fields also returns an empty string
without a warning.

**Schema caveat** — The plugin advertises the OAI Dublin Core schema and
namespace for `thesis`, while the record wrapper uses ETD-MS 1.1. Verify
the XML against the receiving harvester's requirements before relying on it.

## Customize the View

The plugin passes the entity ID to the first contextual filter. It uses
rendered field **labels** as keys in `templates/thesis.html.twig`. Keep
labels unique and preserve the separators below. If several rows supply
the same label, the last nonempty value wins.

| Field label | Template behaviour |
| --- | --- |
| `title`, `subtitle` | Title and optional subtitle. The bundled View omits `subtitle`. |
| `abstract` | Description with the abstract role. |
| `linked_agent` | Pipe-separated pairs such as `Author:Jane Doe\|Advisor:Alex Lee`. Exact role `Author` produces a creator. Other roles produce contributors. |
| `linked_agent_vocabulary` | Comma-separated types in agent order. Twig computes the type but does not emit it. |
| `subject_topic` | One subject per pipe-separated value. |
| `genre` | Resource type. |
| `publisher`, `country_of_publication` | Publisher text and country attribute. |
| `language_iso6392b` | One language per pipe-separated code. |
| `date_issued` | First space-delimited token of the rendered date. |

To expose another field, give it a label in the View and reference
`elements.your_label` in Twig. On an installed site, update the active
View through Views or configuration import. Editing `config/install`
alone only affects subsequent installations.
