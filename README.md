# codigo-
class DemoController &lt; ApplicationController def test name=params[:name] query="SELECT * FROM users WHERE name='"+name+"'" result=User.find_by_sql(query) if result.any? render plain:"OK" else render plain:"ERROR" end end end
