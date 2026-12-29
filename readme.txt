=== WPGraphQL Content Blocks ===
Contributors: blakewpe, chriswiegman, joefusco, matthewguywright, TeresaGobble, thdespou, wpengine
Tags: graphql, headless, blocks, gutenberg, faustjs
Requires at least: 5.8
Tested up to: 7.2
Stable tag: 4.8.10
Requires PHP: 7.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html
Requires Plugins: wp-graphql

Query the blocks in your posts and pages as structured data through WPGraphQL.

== Description ==

WPGraphQL Content Blocks adds an `editorBlocks` field to posts, pages and other content types in [WPGraphQL](https://wordpress.org/plugins/wp-graphql/). Instead of a single string of rendered HTML, a headless frontend gets each block with its name, its attributes as typed GraphQL fields, and its rendered HTML, so it can render every block with its own component.

* Core blocks and blocks registered by themes and plugins get GraphQL types generated from their `block.json` attributes, such as `CoreParagraph` and `CoreImage`.
* By default, `editorBlocks` returns nested blocks in one list, with `clientId` and `parentClientId` fields to rebuild the hierarchy. `editorBlocks(flat: false)` returns only top-level blocks, each with its `innerBlocks`.
* Object attributes can be given typed fields with the `wpgraphql_content_blocks_object_typing_{block_name}` filter, so their properties can be queried one by one.

It works with any frontend that can send GraphQL queries, and [Faust.js](https://faustjs.org/) uses it to render blocks.

Example query:

    {
      posts {
        nodes {
          editorBlocks {
            __typename
            name
            clientId
            parentClientId
            ... on CoreParagraph {
              attributes {
                content
              }
            }
          }
        }
      }
    }

For guides and more examples, see the [documentation on GitHub](https://github.com/wpengine/wp-graphql-content-blocks).

== Installation ==

1. Install and activate [WPGraphQL](https://wordpress.org/plugins/wp-graphql/).
2. Install and activate this plugin from Plugins → Add New.
3. Open the GraphiQL IDE under GraphQL in the admin menu and query `editorBlocks` on a post or page.

There are no settings to configure.

== Frequently Asked Questions ==

= Which blocks are supported? =

Every block that's registered on the site and allowed for the post type, including core blocks and blocks from themes and plugins. Each gets a GraphQL type named after the block, such as `CoreParagraph` for `core/paragraph`.

= How do I query nested blocks such as columns? =

By default, `editorBlocks` returns every block, including inner blocks, in one list. Each block's `parentClientId` points to the `clientId` of the block that contains it. To get a tree instead, use `editorBlocks(flat: false)` and read each block's `innerBlocks`.

= Why are some of my block's attributes missing? =

The plugin can only expose attributes that the block declares in its `block.json`. Attributes stored only in the block's markup and not declared there aren't available.

= Where can I report a bug or ask for a feature? =

Open an issue on [GitHub](https://github.com/wpengine/wp-graphql-content-blocks/issues).

== Changelog ==

= 4.8.10 =


### Bug Fixes

* read the block's own post for post terms and stop post content nesting itself ([#543](https://github.com/wpengine/wp-graphql-content-blocks/issues/543)) ([e5706a6](https://github.com/wpengine/wp-graphql-content-blocks/commit/e5706a6db097f527816b6ab238dcfe623190f6a0))
* require WordPress 5.8 and mark the plugin tested up to 7.2 ([#563](https://github.com/wpengine/wp-graphql-content-blocks/issues/563)) ([5b04a94](https://github.com/wpengine/wp-graphql-content-blocks/commit/5b04a94e6c7e7e40293c486e4712821717dfbc23))


### Dependencies

* bump glob from 14.0.4 to 14.0.7 ([#550](https://github.com/wpengine/wp-graphql-content-blocks/issues/550)) ([de3cbe1](https://github.com/wpengine/wp-graphql-content-blocks/commit/de3cbe17114a19b4e8d15a7f958e075173d2d008))

= 4.8.9 =


### Bug Fixes

* resolve block anchors on WordPress 7.0 and later ([#534](https://github.com/wpengine/wp-graphql-content-blocks/issues/534)) ([521be14](https://github.com/wpengine/wp-graphql-content-blocks/commit/521be14d41d99ac894fe7166be402668d5f32393))

= 4.8.8 =


### Bug Fixes

* resolve block anchors from saved attributes ([#527](https://github.com/wpengine/wp-graphql-content-blocks/issues/527)) ([8a7a40b](https://github.com/wpengine/wp-graphql-content-blocks/commit/8a7a40bfe464d1e8470e2410d31c364447193d61))
* return stable block clientId values for unchanged content ([#528](https://github.com/wpengine/wp-graphql-content-blocks/issues/528)) ([1c2dcfe](https://github.com/wpengine/wp-graphql-content-blocks/commit/1c2dcfeb202bd71f8ae55aaa9c28106d5c7c01a8))


### Dependencies

* bump markdown-it and @wordpress/scripts ([#513](https://github.com/wpengine/wp-graphql-content-blocks/issues/513)) ([f8e7f17](https://github.com/wpengine/wp-graphql-content-blocks/commit/f8e7f176a3ae97d630cc065500459641f2124c1f))


### Build System

* **deps-dev:** bump follow-redirects from 1.16.0 to 1.16.1 ([#512](https://github.com/wpengine/wp-graphql-content-blocks/issues/512)) ([57ebd83](https://github.com/wpengine/wp-graphql-content-blocks/commit/57ebd83a002d0b825b67a40e780857912b266046))
* **deps-dev:** bump launch-editor from 2.14.1 to 2.14.2 ([#518](https://github.com/wpengine/wp-graphql-content-blocks/issues/518)) ([2182a18](https://github.com/wpengine/wp-graphql-content-blocks/commit/2182a18a24168314b81a1e51466a2a81137cb65a))

[View the full changelog](https://github.com/wpengine/wp-graphql-content-blocks/blob/main/CHANGELOG.md)