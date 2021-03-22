## Código Descoberto de Tratamento de Intervalo de Tempos



   ``` if (item.Ativo == true && item.Id != model.Id)
                    {
                        if (model.DataInicio <= item.DataInicio && model.DataFim >= item.DataInicio)
                        {
                            item.Ativo = false;
                            db.Entry(item).State = EntityState.Modified;

                        }
                        else if (model.DataInicio <= item.DataInicio && model.DataFim >= item.DataInicio)
                        {
                            item.Ativo = false;
                            db.Entry(item).State = EntityState.Modified;
                        }
                        else if (model.DataInicio >= item.DataInicio && model.DataFim >= item.DataInicio && model.DataInicio <= item.DataFim)
                        {
                            item.Ativo = false;
                            db.Entry(item).State = EntityState.Modified;
                        }

                    } 
```
