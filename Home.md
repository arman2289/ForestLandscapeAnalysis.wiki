Welcome to the ForestLandscapeAnalysis wiki!
# Forest Landscape Analysis Wiki

Welcome to the Forest Landscape Analysis wiki! This wiki provides detailed documentation for the project.

## What is Forest Fragmentation?

Forest fragmentation is the process by which large contiguous forest patches are divided into smaller, isolated patches. This process has significant ecological implications, including:

- Reduced habitat quality for many species
- Creation of edge effects
- Barriers to species movement and gene flow
- Changes in microclimatic conditions
- Alterations in ecosystem processes

## Measuring Fragmentation

The ForestLandscapeAnalysis package uses a pixel-based approach to quantify fragmentation following the methodology of Riitters et al. (2002). This approach classifies forest pixels into five categories:

1. **Interior**: Forest pixels surrounded by forest
2. **Perforated**: Forest pixels forming the inner edge of small clearings
3. **Edge**: Forest pixels forming the outer edge with non-forest areas
4. **Transitional**: Forest pixels in a mixed forest/non-forest environment
5. **Patch**: Small isolated forest pixels surrounded by non-forest