# This rule creates the list of labelled images
rule create_data_distribution:
    input: “create_data_distribution.py”
    output:
        “test.txt”
    shell:'''
    python {input}
    '''