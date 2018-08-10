```yaml
messages:
  prefix: '[Rankup]'
  no_perm: 'You don''t have permission to use this command!' # No permission
  already_highest: You have the highest available rank! # Already highest rank
  next_rank: '&eThe next rank is &f{rank}&e, which price is: &a${price}' # Next rank info
  next_rank_noprice: '&eThe next rank is &f{rank}&e!' # Next rank info (If there is no price)
  next_rank_diff: '&cYou need &a${diff} &cmore to get this rank!' # Price-balance difference
  transaction_error: An error occurred while processing your request! Please notify an Administrator! # Transaction error (If everything is right, this shouldn't show up at all.)
  rank_buy_success: '&aYou successfully bought the &f{rank} &arank!' # Rank successfully buyed
  status: # "/rankup status" texts
    current_rank: '&dCurrent rank: &f{rank}&r'
    next_rank: '&dNext rank: &f{rank}&r'
  reloaded: Plugin reloaded! # Plugin reloaded text
  rank_changed: '&aYour rank successfully changed to &f{rank}&a!' # "/rankup set" text
  rank_changed_other: '&c{player}''s &arank successfully changed to &f{rank}&a!' # "/rankup set" text for other players
  rank_not_found: 'This rank doesn''t exist!' # Unknown rank
  getrank:
    same_rank: You already have this rank! # Already owned rank
    bigger_rank: You already have a bigger rank! # Bigger rank than specified
    not_yet: 'You can''t buy this rank yet.' # Too small rank to buy specified
    rank_diff: '&cYou need &a${diff} &cmore to get the &f{rank} &crank!' # Rank price-player eco difference (+rank name)
  player_not_found: 'The specified player doesn''t exist OR does not have a rank!' # Unknown Player
  other_player_rank: '&e{player}&d''s current rank: &f{rank}&d!' # "/rankup status [player]" text

ranks: # Rank list
  '1':
    name: coal # PermissionsEX (or other unknown supported permission plugin) group name (+getrank name)
    display: '&8Coal' # Displayed name
    priority: 1 # Rank priority (higher=better rank;0=default)
    price: 100 # Price of rank
  '2':
    name: iron
    display: '&7Iron'
    priority: 2
    price: 200
  '3':
    name: gold
    display: '&6Gold'
    priority: 3
    price: 300
  '4':
    name: diamond
    display: '&bDiamond'
    priority: 4
    price: 400
  '5':
    name: emerald
    display: '&aEmerald'
    priority: 5
    price: 500
  '6':
    name: default
    display: '&5None'
    priority: 0
    price: 0
```