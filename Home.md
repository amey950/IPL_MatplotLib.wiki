Welcome to the IPL_MatplotLib wiki!


a = df_p[df_p['is_wicket'] == 1]
 
a.groupby(['bowler','bowling_team'])['id'].count().sort_values(ascending = False).head().plot(kind = 'bar').grid()
 
plt.title('top 5 highest wicket takers and team')     
plt.xlabel('bowlers' )                
plt.ylabel('total_wickets')


![image](https://github.com/amey950/IPL_MatplotLib/assets/88021336/9ecef77f-5c50-46be-bd33-196ca663bd14)
