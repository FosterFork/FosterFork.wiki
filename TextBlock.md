# About

Text blocks are a very simple implementation of a content management system that allows for some content
of the web site to be stored in the SQL database. Text blocks have the following fields:

* `name`, denoting the name the text block is referred to, see below
* `title`, a title that is displayed as header of the text block
* `locale`, an optional locale string that is respected when searching for text blocks
* `body`, the actual content of the text block, (optionally) formatted with Markdown (see below)

When a text block is being searched for in the database, the following precedence logic is applied
regarding the `locale` field:

* A text block with a locale that equals the currently active locale is chosen
* If that fails, a text block with no locale or an empty locale is looked for
* If that fails as well, a dummy text block is created on demand, with a dummy title and body

# Pages

The following pages use text blocks in FosterFork:

* `/imprint`
* `/terms`
* `/about`
* `/contact`
* `/`, or `/projects`, for the "Welcome" Jumbotron.

# Markdown

Markdown is a simple markup language that allows for some text formatting. Please refer to the
[Mastering Markdown page on GitHub](https://guides.github.com/features/mastering-markdown/) for
a comprehensive overview.

# Creating, modifying and deleting

Text blocks can either be maintained through the Rails console, or through the Administrator web
interface, available to administrators under `/admin`.
