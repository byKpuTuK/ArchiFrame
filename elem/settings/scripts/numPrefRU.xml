
<script id="numPrefRU">
  <![CDATA[
    -- Вызывается для каждой доски; доска уже открыта
  -- idpre — добавляется перед ID
  -- Спецсимволы: ! — не виден
  
  -- Массив сечений: iwd — толщина (iWidth), ihg — ширина (iHeight), pfx — префикс для ID
  local sections = {
    { iwd = 50, ihg = 100, pfx = "СТ"  },  -- доска 50x100
    { iwd = 45, ihg = 95,  pfx = "СТ"  },  -- доска 45x95
    { iwd = 50, ihg = 50,  pfx = "БР"  },  -- брусок 50x50
    { iwd = 45, ihg = 45,  pfx = "БР"  },  -- брусок 45x45
    { iwd = 25, ihg = 100, pfx = "ОБР" },  -- доска 25x100 (обрешётка)
  }
  
  -- Возвращает префикс: по сечению, если оно найдено, иначе запасной префикс из третьего параметра
  local function matchSection(iwd, ihg, fallback)
      if fallback = "ПЕР" then 
          return fallback
      for _, sec in ipairs(sections) do
          if math.abs(iwd - sec.iwd) < 0.5 and math.abs(ihg - sec.ihg) < 0.5 then
              return sec.pfx
      end
    end
    return fallback
  end
  -- Основкная функция
  function GetPlankRenumData()
    local t = {}
    local s    = ac_objectget("iElemGroup")
    local iwdh = ac_objectget("iWidth") * 1000   -- толщина
    local ihgh = ac_objectget("iHeight") * 1000   -- ширина
    local res = nil
    
      -- Стойки и вертикальные элементы
    if string.match(s, "^vertical_force") or string.match(s, "^vertical_spacing") or string.match(s, "^vertical_y") then
      res = matchSection(iwdh, ihgh, "СТ")
    elseif string.match(s, "^lintel") or string.match(s, "^balk") or string.match(s, "^reinforce") then
      res = matchSection(iwdh, ihgh, "БАЛ")
      -- Обвязки стоек верх/низ, двойные обвязки
    elseif string.match(s, "^bottom_force") or string.match(s, "^2ndbottom_force") or string.match(s, "^top_force") or string.match(s, "^2ndtop_force") or string.match(s, "^contourtilted") then
      res = matchSection(iwdh, ihgh, "ОБ")
    -- Перемычки
    elseif string.match(s, "^nogging") or string.match(s, "^lintel") then
      res = matchSection(iwdh, ihgh, "ПЕР")
    -- Вертикальные элементы
    elseif string.match(s, "^vertical") then
      res = matchSection(iwdh, ihgh, "ВЕРТ")
    end
  
    if res then
      t.idpre = res .. " "
    end
    return t
  end
]]>
          </script>
