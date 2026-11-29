[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Reproduce the protocol inventory

Use a clone of the [public server source](https://github.com/nightstalker6669/EQEmu) with commit `d7ac36f9b3a63a107e105f2a0399a49dcba69b29` available. Save the Python below as `generate.py`. In a virtual environment with `tree-sitter` and `tree-sitter-cpp` installed, run `python generate.py /path/to/EQEmu /path/to/empty-output > inventory.json`. The command reads tracked source through Git, writes Markdown pages, checks the internal reference targets and emits counts and source checksums.

Inventory coverage includes active opcode assignments, explicit zero placeholders, commented examples and shared enum or translator names absent from the map. The type inventory counts declared bodies, including nested anonymous records, enums and inactive examples. Type names and fields are drawn from C++ syntax. A calculated size is only a packed declaration size. Direction evidence comes from explicit translation registrations and selected server-side dispatch or construction sites. For variable formats, use the source serializers.

~~~python
#!/usr/bin/env python3
"""Generate the wiki inventory from tracked files at the pinned release commit.

Usage: python generate.py <EQEmu checkout> <output directory>
Requires tree-sitter and tree-sitter-cpp. Inputs come from git show, not the checkout.
"""
import collections
import hashlib
import json
import re
import subprocess
import sys
from pathlib import Path

from tree_sitter import Language, Parser
import tree_sitter_cpp

repo, out = map(Path, sys.argv[1:])
commit = 'd7ac36f9b3a63a107e105f2a0399a49dcba69b29'
site = 'https://github.com/nightstalker6669/EQEmu'
wiki = site + '/wiki/'
parser = Parser(Language(tree_sitter_cpp.language()))

def git(*args):
    return subprocess.check_output(['git', '-C', str(repo), *args])

files = set(git('ls-tree', '-r', '--name-only', commit).decode().splitlines())
mapfile = 'utils/patches/patch_RoF2.conf'
enumfile = 'common/emu_oplist.h'
opsfile = 'common/patches/rof2_ops.h'
translator = 'common/patches/rof2.cpp'
native = 'common/patches/rof2_structs.h'
shared = 'common/eq_packet_structs.h'
wire = sorted(x for x in files if re.fullmatch(r'common/(?:housing/\w+_wire|fellowship/rof2_wire|mercenary/rof2_wire|shroud/wire|guild_banner_wire|rof2_monster_task_wire|fungal_item_operation_wire|reward_selection_wire_identity)\.h', x))
cache = {}
def get(path):
    if path not in cache:
        cache[path] = git('show', f'{commit}:{path}').decode('utf-8', 'replace')
    return cache[path]

def src(path, line=None, end=None, label='source'):
    if path not in files:
        raise ValueError(path)
    fragment = f'#L{line}' if line else ''
    if end and line and end > line:
        fragment += f'-L{end}'
    return f'[{label}]({site}/blob/{commit}/{path}{fragment})'

def link(slug, label=None, anchor=''):
    return f'[{label or slug}]({wiki}{slug}{anchor})'

def nav():
    return ' · '.join(link(slug, name) for slug, name in [
        ('RoF2-Protocol','Protocol home'),('RoF2-Opcode-Index','Opcode index'),
        ('RoF2-Layout-Index','Layout index'),('RoF2-Wire-Formats','Serialized formats')]) + '\n\n'

def write(name, body):
    (out / (name + '.md')).write_text(nav() + body.rstrip() + '\n', encoding='utf-8')

def clean(s):
    return ' '.join(s.split())

def code(s):
    return '`' + s.replace('|', r'\|').replace('`', '') + '`'

def row(*cells):
    return '| ' + ' | '.join(cells) + ' |\n'

def grouped(items, limit):
    for i in range(0, len(items), limit):
        yield items[i:i+limit]

def off_lines(text):
    start, disabled = [], set()
    for i, line in enumerate(text.splitlines(), 1):
        if re.match(r'^\s*#\s*if\s+0\b', line):
            start.append(i)
        if start:
            disabled.add(i)
        if re.match(r'^\s*#\s*endif\b', line) and start:
            start.pop()
    return disabled

record_types = {'struct_specifier','union_specifier','class_specifier','enum_specifier'}
def nodes(node):
    yield node
    for child in node.named_children:
        yield from nodes(child)

def node_text(node):
    return node.text.decode('utf-8', 'replace')

def layout_records(path):
    text = get(path)
    tree = parser.parse(text.encode())
    disabled = off_lines(text)
    records = []
    for node in nodes(tree.root_node):
        body = node.child_by_field_name('body')
        if node.type not in record_types or body is None:
            continue
        name = node.child_by_field_name('name')
        kind = node.type.removesuffix('_specifier')
        line = node.start_point.row + 1
        owner = node.parent
        if name is not None:
            label = node_text(name)
        elif owner.type == 'type_definition':
            declarator = owner.child_by_field_name('declarator')
            label = node_text(declarator)
        else:
            ancestor = owner
            while ancestor and ancestor.type not in record_types:
                ancestor = ancestor.parent
            context = ancestor.child_by_field_name('name') if ancestor else None
            label = f'{node_text(context)} anonymous {kind} at L{line}' if context else f'Anonymous {kind} at L{line}'
        fields = []
        for member in body.named_children:
            if member.type in {'field_declaration','enumerator','declaration','type_definition'}:
                nested = next((c for c in member.named_children if c.type in record_types and c.child_by_field_name('body')), None)
                fields.append((member, nested))
        records.append(dict(path=path, name=label, kind=kind, start=line,
                            end=node.end_point.row+1, active=line not in disabled,
                            node=node, fields=fields))
    if path == native and tree.root_node.has_error:
        raise ValueError('Canonical header did not parse cleanly')
    return records

layouts = {path: layout_records(path) for path in [native, shared, *wire]}
by_origin = {(r['path'],r['start'],r['node'].start_point.column):r
             for records in layouts.values() for r in records}
lookup = {}
for records in layouts.values():
    for r in records:
        if r['active'] and re.fullmatch(r'\w+',r['name']):
            lookup.setdefault((r['path'],r['name']),r)
scalar = {'uint8':1,'int8':1,'uint16':2,'int16':2,'uint32':4,'int32':4,'uint64':8,'int64':8,
          'uint8_t':1,'int8_t':1,'uint16_t':2,'int16_t':2,'uint32_t':4,'int32_t':4,
          'uint64_t':8,'int64_t':8,'char':1,'unsigned char':1,'signed char':1,
          'float':4,'double':8}

def explicit_sizes(path):
    return {m[1]:(int(m[2],0),get(path).count('\n',0,m.start())+1) for m in re.finditer(
        r'static_assert\s*\(\s*sizeof\s*\(\s*(\w+)\s*\)\s*==\s*(0x[0-9a-fA-F]+|\d+)', get(path))}
asserted = {p:explicit_sizes(p) for p in layouts}

def field_width(field, path, visited):
    declaration = clean(node_text(field))
    if '/*' in declaration or '//' in declaration:
        return None
    m = re.fullmatch(r'([\w :]+?)\s+(\w+)((?:\[\d+\])*)\s*;', declaration)
    if not m:
        return None
    typ, _, arrays = m.groups()
    length = scalar.get(typ)
    if length is None:
        nested = lookup.get((path,typ))
        if not nested:
            return None
        length = packed_size(nested,visited)
    if length is None:
        return None
    for part in re.findall(r'\[(\d+)\]',arrays):
        if int(part) in (0,1):
            return None   # In this corpus these can be flexible payload markers.
        length *= int(part)
    return length

def packed_size(r, visited=frozenset()):
    key = (r['path'],r['start'])
    if key in visited or r['path'] not in (native,shared) or not r['active']:
        return None
    if r['name'] in asserted[r['path']]:
        return asserted[r['path']][r['name']][0]
    if (not r['fields'] or r['kind'] not in ('struct','union') or
            any(c.type == 'base_class_clause' for c in r['node'].named_children) or
            any(c.type not in ('field_declaration','comment') for c in r['node'].child_by_field_name('body').named_children)):
        return None
    widths = [field_width(f,r['path'],visited|{key}) if nested is None else None for f,nested in r['fields']]
    if None in widths:
        return None
    return sum(widths) if r['kind']=='struct' else max(widths)

def size_label(r):
    result = packed_size(r)
    assertion = asserted[r['path']].get(r['name'])
    if assertion and r['active']:
        return f'{assertion[0]} B (' + src(r['path'],assertion[1],label='asserted sizeof') + ')'
    if result is not None:
        return f'{result} B (packed declaration)'
    if not r['active']:
        return 'Inactive example'
    return 'Size not derived'

def sort_layouts(records):
    return sorted(records,key=lambda r:(r['name'].casefold(),r['start']))

section_map = {}
for stem, paths, chunk in [
    ('RoF2-Layouts',[native],30),('RoF2-Shared-Layouts',[shared],38),
    ('RoF2-Feature-Layouts',wire,30)
]:
    if len(paths)==1:
        buckets = list(grouped(sort_layouts(layouts[paths[0]]),chunk))
    else:
        buckets = list(grouped([r for p in paths for r in sort_layouts(layouts[p])],chunk))
    for i, batch in enumerate(buckets,1):
        slug=f'{stem}-{i:02d}'
        title=f'{batch[0]["name"]} to {batch[-1]["name"]}' if len(paths)==1 else f'Part {i}'
        section_map[slug]=(stem,title,batch)
        for r in batch:
            r['slug']=slug
            r['anchor']=f'#{re.sub(r"[^a-z0-9_-]+", "-", r["name"].lower()).strip("-")}-l{r["start"]}'

def type_link(r):
    return link(r['slug'],r['name'],r['anchor'])

def type_refs(text, default=shared):
    picked = {}
    for m in re.finditer(r'(?:(?:RoF2::)?(structs)::)?\b([A-Za-z_][A-Za-z_0-9]*)\b',text):
        name = m[2]
        path = native if m[1] else default
        key = (path,name)
        if key in lookup:
            picked[key]=lookup[key]
    return list(picked.values())

map_rows = []
commented = []
groups = [
    (1,'World','World login and character select'),(61,'Zone-Entry','Zone entry and startup'),
    (118,'Achievements-Guild-GM','Achievements, guild and GM'),
    (186,'General','General gameplay and system messages'),
    (294,'General-Later','More gameplay and system messages'),(395,'Expeditions-Mercenaries','Expeditions and mercenaries'),(439,'Items-Commerce','Loot, items, trade and merchants'),
    (506,'Groups-Adventures','Tribute, adventures, groups and raids'),(589,'Tasks-Social','Commands, tasks, titles and mail'),
    (650,'Legacy-Login','Legacy, petitions, login and raw messages'),(770,'Housing','Housing and trophies'),
    (845,'Fellowship-Shrouds','Fellowships, mercenary management and shrouds')
]
for i,line in enumerate(get(mapfile).splitlines(),1):
    if re.match(r'^\s*OP_',line):
        match = re.fullmatch(r'\s*(OP_\w+)\s*=\s*(0x[\da-fA-F]+)\s*(?:#\s*(.*))?',line)
        assert match,(i,line)
        name,raw,note = match.groups()
        key = [group for start,group,_ in groups if start<=i][-1]
        map_rows.append(dict(name=name,raw=raw,key=key,value=int(raw,16),line=i,note=note))
    elif m:=re.match(r'^\s*#\s*(OP_\w+)\s*=\s*([^#]*)(?:#\s*(.*))?',line):
        commented.append((m[1],m[2].strip(),m[3],i))
assert len(map_rows)==sum(1 for l in get(mapfile).splitlines() if re.match(r'^\s*OP_',l))
mappings = {r['name']:r for r in map_rows}
assert len(mappings)==len(map_rows)
enum = {m[1]:get(enumfile).count('\n',0,m.start())+1 for m in re.finditer(r'^[ \t]*N\((OP_\w+)\)',get(enumfile),re.M)}
by_value=collections.defaultdict(list)
for r in map_rows:
    if r['value']:
        by_value[r['value']].append(r)
ecode = collections.defaultdict(dict)
for i,line in enumerate(get(opsfile).splitlines(),1):
    if m:=re.fullmatch(r'\s*([ED])\((OP_\w+)\)\s*',line):
        ecode[m[2]][m[1]]=i
translation = collections.defaultdict(dict)
text=get(translator)
markers=list(re.finditer(r'^[ \t]*(ENCODE|DECODE)\((OP_\w+)\)[ \t]*(?=\s*\{)',text,re.M))
def translator_body(start):
    opening = re.match(r'\s*\{',text[start:])
    assert opening
    depth=1
    begin=start+opening.end()
    lexer = re.compile(r"""//[^\n]*|/\*[\s\S]*?\*/|"(?:\\.|[^"\\])*"|'(?:\\.|[^'\\])*'|[{}]""")
    for token in lexer.finditer(text,begin):
        if token[0]=='{':
            depth+=1
        elif token[0]=='}':
            depth-=1
            if depth==0:
                return text[begin:token.start()]
    raise ValueError(f'Unclosed translator body at {start}')

for m in markers:
    start=text.count('\n',0,m.start())+1
    body=translator_body(m.end())
    entries=type_refs(body)
    forward=sorted(set(re.findall(r'(?:ENCODE|DECODE)_FORWARD\((OP_\w+)\)',body)))
    assert m[1][0] not in translation[m[2]],m[2]
    translation[m[2]][m[1][0]]=dict(line=start,types=entries,forward=forward)

features = [
    ('Housing','common/housing/plot_find_wire.h','extensions/rof2/housing/protocol/housing-wire-reference.json'),
    ('Fellowships','common/fellowship/rof2_wire.h','extensions/rof2/fellowship/protocol/recovered-layouts.json'),
    ('Mercenaries','common/mercenary/rof2_wire.h','common/mercenary/PROTOCOL.md'),
    ('Spirit Shrouds','common/shroud/wire.h','extensions/rof2/spirit-shrouds/protocol/opcodes.json'),
    ('Guild banners','common/guild_banner_wire.h',None),
    ('Monster missions','common/rof2_monster_task_wire.h',None)
]
handlers = collections.defaultdict(dict)
for path, prefix in [('zone/client_packet.cpp','Zone'),('world/client.cpp','World'),('loginserver/client.cpp','Login')]:
    src_text=get(path)
    # Zone registration and the world switch are direct input evidence.
    for i,line in enumerate(src_text.splitlines(),1):
        line=line.lstrip()
        if line.startswith(('//','/*','*')):
            continue
        if prefix=='Zone':
            m=re.match(r'(?:ConnectedOpcodes|ConnectingOpcodes)\[(OP_\w+)\]\s*=\s*&Client::(\w+)',line)
        else:
            m=re.match(r'case\s+(OP_\w+)\s*:',line)
        if m:
            handlers[m[1]].setdefault(prefix+' input',(path,i))
        if m:=re.search(r'\bnew\s+EQApplicationPacket\(\s*(OP_\w+)',line):
            handlers[m[1]].setdefault(prefix+' packet construction',(path,i))
            if n:=re.search(r'\bsizeof\s*\(\s*(\w+)\s*\)',line):
                if r:=lookup.get((shared,n[1])):
                    handlers[m[1]].setdefault('shared type',r)
instrument = collections.defaultdict(set)
for op,directions in translation.items():
    for observation in directions.values():
        for r in observation['types']:
            instrument[r['slug'],r['anchor']].add(op)
for op, paths in handlers.items():
    if r:=paths.get('shared type'):
        instrument[r['slug'],r['anchor']].add(op)

def opcode_link(op):
    if op in mappings:
        return link('RoF2-Opcodes-'+mappings[op]['key'],op,'#'+op.lower())
    return link('RoF2-Opcodes-Unlisted',op,'#'+op.lower()) if op in unlisted else code(op)

def value(r):
    v=f'0x{r["value"]:04x}'
    if v.lower()!=r['raw'].lower():
        return code(v)+' ('+code(r['raw'])+' in config)'
    return code(v)

def state(r):
    if not r['value']:
        return 'Zero / unmapped'
    if len(by_value[r['value']])>1:
        return f'Shared value ({len(by_value[r["value"]])} names)'
    return 'Assigned'

# Selected directly documented wire cases where a generic declaration lookup
# cannot distinguish directions, empty payloads or variable tails.
observed_layouts = {
    'OP_MercenarySwitch': ('Client request is 4 B (roster index). The server response is 12 B (first word, delay, result).',
        ['MercenarySwitchRequest_Struct','MercenarySwitchResponse_Struct'],'zone/client_packet.cpp',11138,11167),
    'OP_MercenaryAssist': ('The RoF2 client request has a one-byte marker, 0x30.',
        ['MercenaryAssist_Struct'],'zone/client_packet.cpp',11126,11136),
    'OP_MercenaryAutoAssist': ('The RoF2 client request is a one-byte 0 or 1 setting.',
        ['MercenaryAutoAssist_Struct'],'zone/client_packet.cpp',11235,11249),
    'OP_MercenaryCurrencyMessage': ('Server message with a flag and currency ID followed by a NUL-terminated text prefix. The asserted C++ size includes a one-byte placeholder.',
        ['MercenaryCurrencyMessage_Struct'],'common/mercenary/PROTOCOL.md',40,40),
    'OP_MercenaryRestoreReady': ('Server notification with a 0-byte application payload.',
        [],'zone/merc.cpp',5289,5291),
    'OP_FindPersonRequest': ('Housing plot searches and ordinary Find Person requests can share this message path. The housing helper checks its own 40-byte request form.',
        [],'common/housing/plot_find_wire.h',6,16),
    'OP_ZoneSpawns': ('Server spawn output is serialized field by field. Optional content and strings vary by spawn.',
        [],translator,4701,4789),
    'OP_CharInventory': ('Server inventory output writes a count and serialized item data. Length varies with the items.',
        [],translator,1178,1220),
}
for op,(_,names,_,_,_) in observed_layouts.items():
    assert op in mappings
    for name in names:
        r=lookup[native,name]
        instrument[r['slug'],r['anchor']].add(op)

def opcode_entry(r):
    op=r['name']; out=[f'### {op}\n\n{value(r)} · {state(r)} · {src(mapfile,r["line"],label="Mapping")}']
    if op in enum:
        out[-1]+=' · '+src(enumfile,enum[op],label='Server enum')
    out[-1]+='\n\n'
    if r['note']:
        out.append('Mapping comment: '+r['note'].replace('<','&lt;').replace('>','&gt;')+'\n\n')
    if r['value'] and len(by_value[r['value']])>1:
        out.append('Same numeric value: '+', '.join(opcode_link(x['name']) for x in by_value[r['value']] if x['name']!=op)+'.\n\n')
    evidence=[]
    for direction,label in [('E','S→C encode'),('D','C→S decode')]:
        if direction in ecode[op]:
            evidence.append(src(opsfile,ecode[op][direction],label=label+' registered'))
        if observed:=translation[op].get(direction):
            item=src(translator,observed['line'],label=label+' body')
            if observed['types']:
                item+=' · Types referenced: '+', '.join(type_link(r) + (' (shared)' if r['path']==shared else ' (RoF2)') for r in observed['types'])
            if observed['forward']:
                item+=' · Forwards to '+', '.join(opcode_link(x) for x in observed['forward'])
            evidence.append(item)
    for name,location in handlers[op].items():
        if name=='shared type':
            evidence.append('Shared construction type '+type_link(location))
        else:
            evidence.append(src(location[0],location[1],label=name))
    if layout:=observed_layouts.get(op):
        description,names,path,line,end=layout
        specific=description+' '+src(path,line,end,label='Payload evidence')
        if names:
            specific+=' · '+', '.join(type_link(lookup[native,n]) for n in names)
        out.append(specific+'\n\n')
    if evidence:
        out.append(' · '.join(evidence)+'\n\n')
    elif not layout:
        out.append('Direction and payload layout are undetermined in this index.\n\n')
    return ''.join(out)

def enforce_size():
    for p in out.glob('*.md'):
        if p.stat().st_size>440_000:
            raise ValueError(f'{p.name}: page too large')

out.mkdir(parents=True,exist_ok=True)
for _,key,title in groups:
    batch = [r for r in map_rows if r['key']==key]
    body=f'## {title}\n\n{len(batch)} source-order assignments. The full index supports Ctrl+F by opcode name or hexadecimal value.\n\n'
    body+=''.join(opcode_entry(r) for r in batch)
    write('RoF2-Opcodes-'+key,body)

unlisted=sorted((set(enum)|set(ecode)|set(translation))-set(mappings))
body='## Names without a mapping row\n\nThese names occur in the shared emulator inventory or RoF2 translator. Their numeric assignment is absent from this RoF2 file.\n\n'
for op in unlisted:
    pointers=[]
    if op in enum:
        pointers.append(src(enumfile,enum[op],label='Shared enum'))
    for k,line in ecode[op].items():
        pointers.append(src(opsfile,line,label='Encode registration' if k=='E' else 'Decode registration'))
    for k,val in translation[op].items():
        pointers.append(src(translator,val['line'],label='Encoder body' if k=='E' else 'Decoder body'))
    body+=f'### {op}\n\n'+ ' · '.join(pointers)+'\n\n'
body+='\n## Commented assignment examples\n\n'
for op,raw,note,i in commented:
    body+=f'- {code(op)} · {code(raw) if raw else "No literal"} · {src(mapfile,i)}\n'
write('RoF2-Opcodes-Unlisted',body)

body='## Opcode index\n\nUse **Ctrl+F** for an exact `OP_*` name or hexadecimal value. Open any opcode for translation and dispatch evidence.\n\n'
body+=row('Opcode','Hex','Mapping state','Source')+row('---','---','---','---')
for r in sorted(map_rows,key=lambda r:r['name'].casefold()):
    body+=row(opcode_link(r['name']),value(r),state(r),src(mapfile,r['line'],label='line'))
body+='\n## Names without a map row\n\n'
body+=' · '.join(opcode_link(op) for op in unlisted)+'\n\n'
body+=link('RoF2-Opcodes-Unlisted','Unlisted names and commented examples')+'\n\n## Shared nonzero values\n\n'
for v,batch in sorted(by_value.items()):
    if len(batch)>1:
        body+=f'- {code(f"0x{v:04x}")} · '+', '.join(opcode_link(r['name']) for r in batch)+'\n'
write('RoF2-Opcode-Index',body)

def render_layout(r):
    note = 'Source-defined layout'
    if r['path']==shared:
        note = 'Shared emulator type. Its presence here does not establish a RoF2 wire layout.'
    elif r['path']!=native:
        note = 'Feature serializer or helper declaration. Confirm payload shape in its read and write routines.'
    body=f'### {r["name"]} L{r["start"]}\n\n'
    body+=f'{r["kind"].capitalize()} · {note} · {size_label(r)} · {src(r["path"],r["start"],r["end"])}\n\n'
    if ops:=instrument.get((r['slug'],r['anchor'])):
        body+='Referenced by: '+', '.join(opcode_link(x) for x in sorted(ops))+'\n\n'
    if not r['fields']:
        return body+'No field declarations recorded here. See source for methods or an empty declaration.\n\n'
    labels = []
    calculated = r['kind']=='struct' and r['path'] in (native,shared) and packed_size(r) is not None
    widths = [field_width(f,r['path'],frozenset()) if not nested else None for f,nested in r['fields']]
    calculated = calculated and None not in widths and sum(widths) == packed_size(r)
    offset=0
    for (f,nested),width in zip(r['fields'],widths):
        if nested:
            child=by_origin[r['path'],nested.start_point.row+1,nested.start_point.column]
            tail=clean(f.text[nested.end_byte-f.start_byte:].decode('utf-8','replace')).removesuffix(';')
            label=type_link(child)+(f' as {code(tail)}' if tail else '')
        else:
            label=code(clean(node_text(f)))
        if calculated:
            label=f'`+{offset}` '+label
            offset+=width
        if f.start_point.row==f.end_point.row:
            original=get(r['path']).splitlines()[f.start_point.row]
            comment=original[f.end_point.column:]
            if comment.lstrip().startswith('//'):
                note=clean(comment.lstrip()[2:])
                if 5<=len(note)<=135:
                    label+=' — '+note.replace('&','&amp;').replace('<','&lt;').replace('>','&gt;')
        labels.append('- '+label)
    body+='\n'.join(labels)+'\n\n'

    return body

for slug,(kind,title,batch) in section_map.items():
    headings={'RoF2-Layouts':'RoF2 patch layouts','RoF2-Shared-Layouts':'Shared packet types','RoF2-Feature-Layouts':'Feature layout helpers'}
    body=f'## {headings[kind]} · {title}\n\n'
    body+='Fields are shown in declaration order. Unknown fields retain their source names.\n\n'
    write(slug,body+''.join(render_layout(r) for r in batch))

body='## Packet layout index\n\nUse **Ctrl+F** for a type name. Each entry links to fields and the pinned declaration.\n\n'
for kind, heading in [('RoF2-Layouts','RoF2 patch layouts'),('RoF2-Shared-Layouts','Shared packet header'),('RoF2-Feature-Layouts','Feature serialization headers')]:
    body+=f'### {heading}\n\n'
    for slug,(k,title,batch) in section_map.items():
        if k==kind:
            body+=f'- {link(slug,title)} ({len(batch)} declarations)\n'
    body+='\n'+row('Type','Kind','Size or scope')+row('---','---','---')
    for r in sort_layouts([r for k,_,batch in section_map.values() if k==kind for r in batch]):
        body+=row(type_link(r),r['kind'],size_label(r))
    body+='\n'
write('RoF2-Layout-Index',body)
body='''## Serialized payloads and layout caveats

A packet can have several payload shapes under one opcode. Fixed headers may be followed by counted rows, strings, or action-dependent tails. A packed C++ declaration gives an in-memory layout under the declared packing. Array placeholders, dynamic containers and serializer-specific encodings can change the packet’s length. The index gives a size only when the declaration is statically asserted or uses conservatively countable fixed-width packed fields.

**Translator workflow.** The RoF2 strategy identifies the patch, loads its opcode map and registers translation hooks. Encode means server representation to client wire form. Decode means client wire form to server representation. A direct translator can name both an internal and a RoF2 type. A forwarded or serialized packet can require reading another routine or a field-by-field writer. Shared types are shown for comparison.

'''
body+=src(translator,label='RoF2 translator')+' · '+src(opsfile,label='Translation registrations')+' · '+src(native,label='RoF2 packet declarations')+' · '+src(shared,label='Shared packet declarations')+'\n\n'
for feature,header,notes in features:
    body+=f'### {feature}\n\n'+src(header,label='Serializer / parser')+((' · '+src(notes,label='Protocol evidence')) if notes else '')+'\n\n'
body+='### Additional feature layouts\n\n'
for path in wire:
    subset=layouts[path]
    related=', '.join(link(s) for s in sorted({r['slug'] for r in subset}))
    body+=f'- {src(path,label=path)}'+(f' · {related}' if related else '')+'\n'
write('RoF2-Wire-Formats',body)

assigned=sum(r['value']!=0 for r in map_rows)
zero=len(map_rows)-assigned
shared_values=sum(len(rs)>1 for rs in by_value.values())
body=f'''## May 10, 2013 RoF2 protocol reference

This reference describes the public EQEmu implementation shipped in [r47]({site}/releases/tag/rof2-ci-r47-a1-{commit[:12]}), pinned to {code(commit)}. Use the opcode index to search by name or hex and the layout index to search by type.

- {link('RoF2-Opcode-Index','Opcode index')} covers **{len(map_rows)} mapping rows**, including **{assigned} nonzero assignments** and **{zero} zero placeholders**. **{shared_values} nonzero values** appear under more than one name.
- {link('RoF2-Layout-Index','Layout index')} covers **{len(layouts[native])} RoF2 declarations**, **{len(layouts[shared])} shared header declarations**, and **{sum(len(layouts[p]) for p in wire)} declarations in dedicated feature wire headers**. Counts include nested records, enums and marked inactive examples.
- {link('RoF2-Wire-Formats','Serialized formats and layout caveats')} links feature protocol evidence, serializer code and shared layouts.

### Browse by packet family

'''
body+=''.join(f'- {link("RoF2-Opcodes-"+key,title)}\n' for _,key,title in groups)
body+='\n### Reading the evidence\n\n'
body+='A nonzero assignment is a mapping. A zero row supplies no usable opcode. Shared values can have different meanings by direction, session phase or payload. A translator or handler link shows a code path, with no gameplay acceptance implied. Where direction or layout has no established evidence, the entry leaves it undetermined. Shared emulator names and structs can apply to multiple clients.\n\n'
body+=link('RoF2-Protocol-Inventory-Method','Reproduce this inventory')+' · '+src(mapfile,label='Canonical map')+' · '+src(enumfile,label='Server opcode names')+' · '+src(native,label='Canonical RoF2 layouts')+'\n'
write('RoF2-Protocol',body)
generator=Path(__file__).read_text()
method=f"""## Reproduce the protocol inventory

Use a clone of the [public server source]({site}) with commit `{commit}` available. Save the Python below as `generate.py`. In a virtual environment with `tree-sitter` and `tree-sitter-cpp` installed, run `python generate.py /path/to/EQEmu /path/to/empty-output > inventory.json`. The command reads tracked source through Git, writes Markdown pages, checks the internal reference targets and emits counts and source checksums.

Inventory coverage includes active opcode assignments, explicit zero placeholders, commented examples and shared enum or translator names absent from the map. The type inventory counts declared bodies, including nested anonymous records, enums and inactive examples. Type names and fields are drawn from C++ syntax. A calculated size is only a packed declaration size. Direction evidence comes from explicit translation registrations and selected server-side dispatch or construction sites. For variable formats, use the source serializers.

"""
write('RoF2-Protocol-Inventory-Method',method+'~~~python\n'+generator+'\n~~~')
enforce_size()

output_pages={p.stem:p.read_text() for p in out.glob('*.md')}
for file,body in output_pages.items():
    if file=='RoF2-Protocol-Inventory-Method':
        continue
    own_headings=re.findall(r'^### (.+)$',body,re.M)
    assert len(own_headings)==len(set(own_headings)),file
    for slug,anchor in re.findall(re.escape(wiki)+r'([A-Za-z0-9-]+)(#[\w-]+)?',body):
        assert slug in output_pages,(file,slug)
        if anchor:
            headings=re.findall(r'^### (.+)$',output_pages[slug],re.M)
            slugs={'#'+re.sub(r'[^a-z0-9_-]+','-',name.lower()).strip('-') for name in headings}
            assert anchor in slugs,(file,slug,anchor)
for r in map_rows:
    assert f'### {r["name"]}\n' in output_pages['RoF2-Opcodes-'+r['key']]
for records in layouts.values():
    for r in records:
        assert f'### {r["name"]} L{r["start"]}\n' in output_pages[r['slug']]
assert sum(len(x) for x in translation.values()) == len(markers)
assert {(op,d) for op,dirs in ecode.items() for d in dirs} == {(op,d) for op,dirs in translation.items() for d in dirs}
manifest = dict(commit=commit, mapping_rows=len(map_rows), nonzero=assigned, zero=zero,
                distinct_nonzero=len(by_value), reused_nonzero_values=shared_values,
                names_without_map=len(unlisted), commented_examples=len(commented),
                rof2_declarations=len(layouts[native]), shared_declarations=len(layouts[shared]),
                feature_declarations=sum(len(layouts[p]) for p in wire),
                registered_translation_directions=sum(len(v) for v in ecode.values()),
                translator_bodies=len(markers), pages=len(output_pages),
                source_blob_checksums={k:hashlib.sha256(v.encode()).hexdigest() for k,v in sorted(cache.items())})
print(json.dumps(manifest,indent=2))

~~~
