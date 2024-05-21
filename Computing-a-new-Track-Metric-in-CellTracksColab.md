## 3. **Computing a new Track Metric in CellTracksColab**

To bring in a new track metric, follow the steps below:

1. **Metric Selection**: Decide on the metric to compute.
2. **Metric Calculation**: Create a function to compute the metric for each track.
3. **Apply Function to Data**: Use `groupby` and `apply` to compute the metric for each track based on its spots. Do not forget to sort your data according to time before applying your function.
4. **Merge with Track Data**: Integrate the computed metric with the main track data.

### Example: Computing the Forward Migration Index (FMI):

The FMI quantifies cell migration directionality. It's the ratio of total forward displacement to the cell's total path length. 
Below we compute the FMI in 2D and assume that the positive X-direction represents the "forward" direction for the cell's movement.

```python
def calculate_fmi(group):
    group = group.sort_values('POSITION_T')
    deltas = np.sqrt(group['POSITION_X'].diff().fillna(0)**2 + group['POSITION_Y'].diff().fillna(0)**2)
    total_path_length = deltas.sum()
    total_forward_displacement = group['POSITION_X'].diff().fillna(0).sum()
    return pd.Series({'FMI': total_forward_displacement / total_path_length if total_path_length != 0 else 0})

merged_spots_df.sort_values(by=['Unique_ID', 'POSITION_T'], inplace=True)
df_fmi = merged_spots_df.groupby('Unique_ID').apply(calculate_fmi).reset_index()

overlapping_columns = merged_tracks_df.columns.intersection(df_fmi.columns).drop('Unique_ID')
merged_tracks_df.drop(columns=overlapping_columns, inplace=True)
merged_tracks_df = pd.merge(merged_tracks_df, df_fmi, on='Unique_ID', how='left')
```## 3. **Computing a new Track Metric in CellTracksColab**

To bring in a new track metric, follow the steps below:

1. **Metric Selection**: Decide on the metric to compute.
2. **Metric Calculation**: Create a function to compute the metric for each track.
3. **Apply Function to Data**: Use `groupby` and `apply` to compute the metric for each track based on its spots. Do not forget to sort your data according to time before applying your function.
4. **Merge with Track Data**: Integrate the computed metric with the main track data.

### Example: Computing the Forward Migration Index (FMI):

The FMI quantifies cell migration directionality. It's the ratio of total forward displacement to the cell's total path length. 
Below we compute the FMI in 2D and assume that the positive X-direction represents the "forward" direction for the cell's movement.

```python
def calculate_fmi(group):
    group = group.sort_values('POSITION_T')
    deltas = np.sqrt(group['POSITION_X'].diff().fillna(0)**2 + group['POSITION_Y'].diff().fillna(0)**2)
    total_path_length = deltas.sum()
    total_forward_displacement = group['POSITION_X'].diff().fillna(0).sum()
    return pd.Series({'FMI': total_forward_displacement / total_path_length if total_path_length != 0 else 0})

merged_spots_df.sort_values(by=['Unique_ID', 'POSITION_T'], inplace=True)
df_fmi = merged_spots_df.groupby('Unique_ID').apply(calculate_fmi).reset_index()

overlapping_columns = merged_tracks_df.columns.intersection(df_fmi.columns).drop('Unique_ID')
merged_tracks_df.drop(columns=overlapping_columns, inplace=True)
merged_tracks_df = pd.merge(merged_tracks_df, df_fmi, on='Unique_ID', how='left')
```