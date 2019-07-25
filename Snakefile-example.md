This rule creates the list of labelled images. We chose not to use Snakemake for our workflow because we only needed to execute Python scripts to complete data preparation.

```
rule create_data_distribution:
    input: “create_data_distribution.py”
    output:
        “test.txt”
    shell:'''
    python {input}
    '''
```