<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<title>Imagine Role Playing Character Sheet</title>
<link rel="stylesheet" href="imagine_charsheet.css">
<!-- -->
</head>

<table width="1163" border="1" cellpadding="0">
  <tr>
<table width="1163" border="1" cellpadding="1">
  <tr>
    <td scope="col" bgcolor="gray">Imagine Role Playing Character Sheet</td>
    <td scope="col" align="center">&nbsp;Player</td>
    <td scope="col" align="center"><input name="plyrname" type="text" value="Player Name" size="30"></td>
    <td scope="col" align="center">&nbsp;Character</td>
    <td scope="col" align="center"><input name="charname" type="text" value="Character Name" size="30"</td>
  </tr>
</table>
<table width="1163" border="1" cellpadding="1">
  <tr>
    <td align="center">Class</td>
    <td><input name="class" type="text" value="Class" size="8"></td>
    <td align="center">Title</td>
    <td><input name="title" type="text" value="Title" size="8"></td>
    <td align="center">Goal</td>
    <td><input name="goal" type="text" value="Goal" size="8"></td>
    <td align="center">Experience</td>
    <td><input name="experience" type="text" value="Experience" size="8"></td>
    <td align="center">Next Goal</td>
    <td><input name="nxtgoal" type="text" value="Next Goal" size="8"></td>
    <td align="center">Alignment</td>
    <td><input name="alignment" type="text" value="Alignment" size="8"></td>
  </tr>
</table>
<table width="1163" border="1" cellpadding="1">
  <tr>
    <td>Attributes</td>
    <td font-size="8">&nbsp</td>
    <td font-size="8"></td>
    <td font-size="8"></td>
    <td font-size="8"></td>
    <td font-size="8"></td>
    <td font-size="8"></td>
    <td font-size="8"></td>
    <td font-size="8"></td>
  </tr>
</table>
</table>
</table>
<table width="1163" border="1" cellpadding="1">
  <tr>
    <td>&nbsp;Attributes</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
</table>

  <div>
      <h2>Attributes</h2>
    <!-- Rating and saves in 3rd collum in table -->
        <label>(STR) Strength </label><input type="text" name='attr_strength'>
            <br />
        <label>(AGI) Agility </label><input type="text" name='attr_agility'>
            <br />
        <label>(VIT) Vitality </label><input type="text" name='attr_vitality'>
            <br />
        <label>(INT) Intelligence </label><input type="text" name='attr_intelligence'>
            <br />
        <label>(WIS) Wisdom </label><input type="text" name='attr_wisdom'>
            <br />
        <label>(KNW) Knowledge </label><input type="text" name='attr_knowledge'>
            <br />
        <label>(APP) Appearance </label><input type="text" name='attr_appearance'>
            <br />
        <label>(CHM) Charm </label><input type="text" name='attr_charm'>
            <br />
        <label>(SOC) Social Class </label><input type="text" name='attr_socialclass'>
            <br />
        <label>(AUR) Aura </label><input type="text" name='attr_aura'>
            <br />
        <label>(PTY) Piety </label><input type="text" name='attr_piety'>
            <br />
        <label>(WIL) Will Force </label><input type="text" name='attr_willforce'>
            <br />
            <hr />
  </div>
<!-- Characteristics section -->
  <div>
        <p><b>Characteristics</b>
          <label>Endurance:</label><input type="text" name="attr_endurance" />
          <label>Perception:</label><input type="text" name="attr_perception" />
          <label>Affinity:</label><input type="text" name="attr_affinity" />
          <label>Fortune:</label><input type="text" name="attr_fortune" />
        </p>
        <p>
        <p><b>Resistances</b>
          <label>Magic:</label><input type="text" name="attr_magic" />
          <label>Illusion:</label><input type="text" name="attr_illusion" />
          <label>Control:</label><input type="number" name="control" />
          <label>Poison:</label><input type="text" name="attr_poison" />
          <label>Disease:</label><input type="text" name="attr_disease" />
        </p>
        <p><b>Movement</b>
<!-- Extra row needed for hourly, 10 sec, and 1 sec in table -->
          <label>Walk:</label><input type="text" name="attr_walk" />
          <label>Jog:</label><input type="text" name="attr_jog" />
          <label>Run:</label><input type="number" name="attr_run" />
          <label>tbd:</label><input type="text" name="attr_tbd" />
          <label>Jumping:</label><input type="text" name="attr_jumping" />
        </p>
  </div>
<!-- Skill Rating and saves -->
  <div>
      <p><b>Skills Slots:</b>
        <label>Racial Skills: </label><input type="text" name='attr_racialskillslots'>
        <label>Social Skills: </label><input type="text" name='attr_socialskillslots'>
        <label>Class Skills: </label><input type="text" name='attr_classskillslots'>
      </p>
  </div>

<!-- -->

<body>
</body>
</html>
