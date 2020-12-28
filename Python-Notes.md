### How to process dataframe row by row while the original data contains errors:
    data_df = pd.read_csv(csv_file, header=0, error_bad_lines=False)
    result = [{"id": row[1]['id'], "type": row[1]['type'], "content": row[1]['content']} for row in data_df.iterrows()]
--Use [XXX for row in data_df.iterrows()]