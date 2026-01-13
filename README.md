
<!-- README.md is generated from README.Rmd. Please edit that file -->

# quarto_titlepages_with_r

<!-- badges: start -->

<!-- badges: end -->

The goal of quarto_titlepages_with_r is to …

## Rendering via R

If you are rendering your Quarto document from R using
`quarto::quarto_render()`, you must specify the correct format. Using
`output_format = "pdf"` will default to the standard PDF format and will
**not** generate the title page.

Instead, use:

``` r
quarto::quarto_render("example.qmd", output_format = "titlepage-pdf")
#> - The project is out-of-sync -- use `renv::status()` for details.
#> 
#> 
#> processing file: example.qmd
#> 1/7           
#> 2/7 [setup]   
#> 3/7           
#> 4/7 [cars]    
#> 5/7           
#> 6/7 [pressure]
#> 7/7           
#> output file: example.knit.md
#> 
#> pandoc 
#>   to: latex
#>   output-file: example.tex
#>   standalone: true
#>   shift-heading-level-by: -1
#>   number-sections: true
#>   pdf-engine: lualatex
#>   variables:
#>     graphics: true
#>     tables: true
#>   default-image-extension: pdf
#>   
#> metadata
#>   block-headings: true
#>   editor: visual
#>   title: Title Page Example with Background Image
#>   author:
#>     - name: J Kyle Armstrong, PhD
#>       orcid: 0000-0002-4269-0121
#>       email: j.kyle.armstrong@temple.edu
#>       affiliation: Lewis Katz School of Medicine at Temple University Center for Biostatistics & Epidemiology
#>       roles:
#>         - methodology
#>         - software
#>         - visualization
#>       degrees:
#>         - PhD
#>     - name: Huaqing Zhao, PhD
#>       orcid: 0000-0002-0953-4768
#>       affiliation: Lewis Katz School of Medicine at Temple University Center for Biostatistics & Epidemiology
#>       roles:
#>         - supervision
#>         - methodology
#>       url: https://medicine.temple.edu/directory/huaqing-zhao-phd-ms
#>       degress:
#>         - PhD
#>   titlepage: bg-image
#>   titlepage-bg-image: img/corner-bg.png
#>   titlepage-logo: img/logo.png
#>   titlepage-geometry:
#>     - top=1in
#>     - bottom=1in
#>     - right=1in
#>     - left=1in
#>   documentclass: scrbook
#>   classoption:
#>     - open=any
#>     - oneside
#>   titlepage-theme:
#>     elements:
#>       - \titleblock
#>       - \authorblock
#>       - \vfill
#>       - \affiliationblock
#>       - \logoblock
#>       - \footerblock
#>     page-align: left
#>     title-style: plain
#>     title-fontstyle:
#>       - large
#>       - bfseries
#>     title-space-after: 4\baselineskip
#>     subtitle-fontstyle:
#>       - large
#>       - textit
#>     author-style: superscript-with-and
#>     author-fontstyle: large
#>     affiliation-style: numbered-list-with-correspondence
#>     affiliation-fontstyle: large
#>     affiliation-space-after: 0pt
#>     footer-style: plain
#>     footer-fontstyle: large
#>     logo-size: 0.25\textheight
#>     logo-space-after: 2\baselineskip
#>     vrule-width: 1pt
#>     bg-image-size: 0.5\paperwidth
#>     bg-image-location: ULCorner
#>   
#> 
#> Rendering PDF
#> running lualatex - 1
#>   This is LuaHBTeX, Version 1.22.0 (TeX Live 2025) 
#>    restricted system commands enabled.
#>   
#> running lualatex - 2
#>   This is LuaHBTeX, Version 1.22.0 (TeX Live 2025) 
#>    restricted system commands enabled.
#>   
#> 
#> Output created: example.pdf
```

See [setup.qmd](setup.qmd) for the runnable code to perform this
rendering and [example.qmd](example.qmd) for the source document being
rendered. This addresses [Issue
\#210](https://github.com/quarto-dev/quarto-r/issues/210).
