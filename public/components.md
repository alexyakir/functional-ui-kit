# Functional UI Kit: every component

All 16 React components, with when to use each one, an example, and its props as typed in the source code. Needs React 18. `Placement` comes from `@floating-ui/react` and takes values like `'top'` or `'bottom-start'`.

## Setup

```
npm install functional-ui-kit
```

Import the styles once, then each component from its own path:

```jsx
import 'functional-ui-kit/style';
import { FuiButton } from 'functional-ui-kit/fui-button';
```

For dark mode, put `data-theme="dark"` on a parent element. To change colors, spacing or corners, override the CSS variables after the styles are imported, for example `--fui-color-brand`. The Figma library uses the same variable names.

Most components are controlled: you keep the value in state and pass it back in.

## Badge

Assist people to quickly grasp information, status & classification. Provide feedback, and establish trust and security.

```jsx
import { FuiBadge } from 'functional-ui-kit/fui-badge';

<FuiBadge color="green" label="Active" />
```

```ts
type FuiBadgeColor = 'blue' | 'green' | 'red' | 'purple' | 'yellow' | 'neutral';

interface FuiBadgeProps {
  color: FuiBadgeColor
  icon?: JSX.Element
  iconRight?: JSX.Element
  label: string

  ariaLabel?: string
  className?: string
}
```

Defaults: `color: 'blue'`.

## Button

Help people take action by showing how significant they are using: primary, secondary or tertiary hierarchy. You might also need varying button sizes, depending on the interface's complexity. Use actionType to provide feedback about the outcome of actions.

```jsx
import { FuiButton } from 'functional-ui-kit/fui-button';

<FuiButton label="Save" hierarchy="primary" onClick={save} />
<FuiButton label="Delete" actionType="destructive" hierarchy="secondary" onClick={remove} />
```

```ts
interface FuiButtonProps {
  size: 'small' | 'medium' | 'large'
  hierarchy: 'primary' | 'secondary' | 'tertiary'
  actionType: 'neutral' | 'success' | 'destructive'
  disabled?: boolean
  label?: string
  icon?: JSX.Element
  iconRight?: JSX.Element
  isLoading?: boolean
  onClick?: () => void

  ariaLabel?: string
  className?: string
}
```

Defaults: `size: 'medium'`, `hierarchy: 'primary'`, `actionType: 'neutral'`.

## Checkbox

Checkboxes allow people to select multiple options or toggle a single choice. For single selections, consider radio buttons or drop-downs. Note that checkboxes require a submission step, while switches offer real-time interaction.

```jsx
import { FuiCheckbox } from 'functional-ui-kit/fui-checkbox';

<FuiCheckbox checkLabel="Email me updates" checked={checked} onToggle={setChecked} />
```

```ts
interface FuiCheckboxProps {
  checked?: boolean
  indeterminate?: boolean
  disabled?: boolean
  onToggle: (isChecked: boolean) => void
  checkLabel?: string

  ariaLabel?: string
  className?: string
}
```

## Empty

Guide people in the absence of content, reducing confusion, encouraging actions, reinforcing branding, and offering friendly tips or tutorials to help people navigate new situations or create content when no data is available.

```jsx
import { FuiEmpty } from 'functional-ui-kit/fui-empty';

<FuiEmpty
  title="No projects yet"
  description="Create one to get started."
  action={{ label: 'New project', onClick: create, size: 'medium', hierarchy: 'primary', actionType: 'neutral' }}
/>
```

```ts
interface FuiEmptyProps {
  title: string
  description?: string
  action?: FuiButtonProps | JSX.Element
  illustration?: JSX.Element

  className?: string
}
```

## Modal

Present content in a distinct, focused mode, keeping people from interacting with the main view until they intentionally dismiss the modal. Modals can help people to: Receive critical information and, if necessary, act on it. Provide options to confirm or modify their most recent action. Perform a distinct, narrowly scoped task without losing track of their previous context. Focus on a complex task.

```jsx
import { FuiModal } from 'functional-ui-kit/fui-modal';

<FuiModal
  open={open}
  onOpenChange={setOpen}
  showDismiss
  modalHeader={{ modalTitle: 'Delete project?', modalSubtitle: 'This cannot be undone.' }}
  modalFooter={{
    primaryAction: { label: 'Delete', onClick: remove, size: 'medium', hierarchy: 'primary', actionType: 'destructive' }
  }}
/>
```

```ts
interface ModalHeaderConfig {
  modalTitle: string
  layout?: 'horizontal' | 'vertical'
  modalSubtitle?: string
  icon?: JSX.Element
}

interface ModalFooterConfig {
  primaryAction: FuiButtonProps
  secondaryAction?: FuiButtonProps
  footerContent?: string
  layout?: 'horizontal' | 'vertical'
}

interface FuiModalProps {
  open: boolean
  onOpenChange: (nextOpen: boolean) => void
  shouldCloseOnOverlayClick?: boolean
  modalHeader?: JSX.Element | ModalHeaderConfig
  modalBody?: JSX.Element
  modalFooter?: JSX.Element | ModalFooterConfig
  showDismiss?: boolean
  divided?: boolean

  className?: string
}
```

Defaults: `shouldCloseOnOverlayClick: true`.

## Notification

Confirm actions, update people about timely events and provide status updates for processes. When providing an action, opt for non-destructive actions and clear distinctions for destructive ones. The information in notifications is valuable but not critical, aiming for quick and concise updates that people can grasp at a glance.

```jsx
import { FuiNotification } from 'functional-ui-kit/fui-notification';

<FuiNotification type="success" title="Saved" description="Your changes are live." />
```

```ts
interface FuiNotificationProps {
  title: string
  type?: 'neutral' | 'attention' | 'informative' | 'dangerous' | 'success'
  description?: string
  action?: Omit<FuiButtonProps, 'actionType'>
  icon?: JSX.Element

  className?: string
  ariaLabel?: string
}
```

Defaults: `type: 'neutral'`.

## OptionGroup

Embed this component within other components such as Popover or Select to showcase a configurable grouped list of list items or options. Each option can be individually configured, and the grouping allows for versatile customization.

```jsx
import { FuiOptionGroup } from 'functional-ui-kit/fui-option-group';

<FuiOptionGroup
  options={[{ label: 'Fruit', options: [{ label: 'Apple', value: 'apple' }, { label: 'Pear', value: 'pear' }] }]}
  onSelect={setValue}
/>
```

```ts
interface Option {
  label: string
  value: string
  prefix?: JSX.Element
  suffix?: JSX.Element
}

interface OptionGroup {
  label: string
  options: Option[]
}

interface FuiOptionGroupProps {
  options: (Option | OptionGroup)[]
  className?: string
  onSelect?: (value: string) => void
}
```

## Popover

Help people conveniently access functionality or info. Popover is a modular element that appears above other content when triggered. Should ideally not obstruct the element that triggered them or essential content. Including a Close button is recommended for clarity, but a Popover often closes by clicking outside or selecting an item within. Should not be obscured by other elements, except for alerts. Avoid making a Popover too big.

```jsx
import { FuiPopover } from 'functional-ui-kit/fui-popover';

<FuiPopover
  isOpen={open}
  onClickOutside={() => setOpen(false)}
  placement="bottom"
  body={<p>Any content</p>}
>
  <FuiButton label="Open" onClick={() => setOpen(true)} />
</FuiPopover>
```

```ts
interface PopoverHeaderConfig {
  titleText: string
  dismissible?: boolean
  onDismiss?: () => void
}

interface PopoverFooterConfig {
  primaryAction: FuiButtonProps
  secondaryAction?: FuiButtonProps
  footerContent?: string
}

type FuiPopoverProps = {
  body: JSX.Element
  header?: JSX.Element | PopoverHeaderConfig
  footer?: JSX.Element | PopoverFooterConfig
  ariaLabel?: string
  className?: string
  placement?: Placement
  children: React.ReactNode
  isOpen: boolean
  onClickOutside?: () => void
};
```

## Radio

Radio groups are best for selecting a single option from a short list, while Selects are less efficient due to multiple interactions and hidden options. Radio buttons are preferable for lists of around ten or fewer options, as they require just one quick interaction and ensure all choices are visible and easily comparable. If there isn't enough space, try a select instead.

```jsx
import { FuiRadio } from 'functional-ui-kit/fui-radio';

<FuiRadio label="Monthly" checked={plan === 'monthly'} onClick={() => setPlan('monthly')} />
<FuiRadio label="Yearly" checked={plan === 'yearly'} onClick={() => setPlan('yearly')} />
```

```ts
interface FuiRadioProps {
  checked?: boolean
  disabled?: boolean
  label?: string
  onClick: () => void

  ariaLabel?: string
  className?: string
}
```

## Select

Help people choose single or multiple values from a set of options. Consider select when you have 5 or more options. As an alternative, radio buttons or checkboxes can make the interface cleaner and more accessible.

```jsx
import { FuiSelect } from 'functional-ui-kit/fui-select';

<FuiSelect
  type="single-value"
  label="Country"
  placeholder="Choose one"
  options={[{ label: 'Israel', value: 'il' }, { label: 'Japan', value: 'jp' }]}
  value={country}
  onChange={setCountry}
/>
```

```ts
interface Option {
  label: string
  value: string
  prefix?: JSX.Element
  suffix?: JSX.Element
}

interface OptionGroup {
  label: string
  options: Option[]
}

interface FuiNativeSelectProps {
  type: 'native'
  value?: string
  options: (Option | OptionGroup)[]
  onChange: (value: string) => void
  disabled?: boolean
  label?: string
  statusMsg?: FuiStatusMessageProps

  ariaLabel?: string
  className?: string
}

interface FuiSingleSelectProps {
  type: 'single-value'
  value?: string
  options: (Option | OptionGroup)[]
  onChange: (value?: string) => void
  disabled?: boolean
  label?: string
  statusMsg?: FuiStatusMessageProps
  placeholder?: string
  clearable?: boolean

  ariaLabel?: string
  className?: string
}

interface FuiMultiSelectProps {
  type: 'multi-value'
  value: string[]
  options: (Option | OptionGroup)[]
  onChange: (value: string[]) => void
  disabled?: boolean
  label?: string
  statusMsg?: FuiStatusMessageProps
  placeholder?: string
  fixedHeight?: boolean

  ariaLabel?: string
  className?: string
}
```

Defaults: `fixedHeight: true`.

## StatusMessage

Offer inline feedback for one of three status types. It is most effective in compact spaces, alongside form controls, or within inline text.

```jsx
import { FuiStatusMessage } from 'functional-ui-kit/fui-status-message';

<FuiStatusMessage type="invalid" message="Enter a valid email" />
```

```ts
interface FuiStatusMessageProps {
  type: 'invalid' | 'attention' | 'success'
  message: string

  ariaLabel?: string
  className?: string
}
```

## Stepper

Help people make small numeric changes by pressing buttons or typing numbers. The input is also editable for larger value changes since people can directly edit the input field.

```jsx
import { FuiStepper } from 'functional-ui-kit/fui-stepper';

<FuiStepper label="Guests" value={count} onChange={setCount} />
```

```ts
enum FuiStepperDisabled {
  Minus = 'minus',
  Plus = 'plus',
  All = 'all',
};

interface FuiStepperProps {
  value: number
  onChange: (value: number) => void
  disabled?: FuiStepperDisabled
  label?: string
  status?: FuiStatusMessageProps

  className?: string
  ariaLabel?: string
}
```

## Switch

Help people choose between two opposing values. Use for options with immediate effects with clear identification through context or labels if needed. Switch has more visual weight than a checkbox, so it looks better when it controls more functionality, so avoid employing it for minor settings.

```jsx
import { FuiSwitch } from 'functional-ui-kit/fui-switch';

<FuiSwitch on={on} onChange={setOn} ariaLabel="Dark mode" />
```

```ts
interface FuiSwitchProps {
  on: boolean
  onChange: (on: boolean) => void
  size?: 'small' | 'medium'
  disabled?: boolean

  className?: string
  ariaLabel?: string
}
```

## TextInput

Request a small amount of textual information from people, such as a name or an email address. Display a label above the text field to help communicate its purpose. To the extent possible, match the size of a text field to the quantity of anticipated text. Use status to validate fields when it makes sense.

```jsx
import { FuiTextInput } from 'functional-ui-kit/fui-text-input';

<FuiTextInput label="Email" placeholder="you@example.com" value={value} onChange={setValue} />
```

```ts
interface FuiTextInputProps {
  value: string
  onChange: (value: string) => void

  clearable?: boolean
  disabled?: boolean
  label?: string
  placeholder?: string
  status?: FuiStatusMessageProps
  prefix?: JSX.Element
  suffix?: JSX.Element

  ariaLabel?: string
  className?: string
}
```

## Toggle

Help people navigate between mutually exclusive panes of content in the same view or toggle between two or more configurations.

```jsx
import { FuiToggle } from 'functional-ui-kit/fui-toggle';

<FuiToggle
  options={[{ label: 'List', value: 'list' }, { label: 'Grid', value: 'grid' }]}
  value={view}
  onChange={setView}
/>
```

```ts
interface ToggleSegment {
  label: string
  value: string
  disabled?: boolean
  prefix?: JSX.Element
  suffix?: JSX.Element
}

interface FuiToggleProps {
  size?: 'large' | 'medium'
  options: ToggleSegment[]
  value: string
  onChange: (value: string) => void
  disabled?: boolean

  className?: string
  ariaLabel?: string
}
```

Defaults: `size: 'medium'`.

## Tooltip

Offer concise feedback to inform people about the outcomes of actions or provide brief information about interface components when their cursor interacts with them. Prioritize the specific control, use action-oriented language, and keep the messages brief. Tooltips visually stand out by using contrasting colors with the theme interface.

```jsx
import { FuiTooltip } from 'functional-ui-kit/fui-tooltip';

<FuiTooltip tooltipBody="Copy link">
  <FuiButton label="Copy" hierarchy="tertiary" />
</FuiTooltip>
```

```ts
interface FuiTooltipProps {
  children: React.ReactNode
  tooltipBody: React.ReactNode
  placement?: Placement
  openDelay?: number
  closeDelay?: number

  ariaLabel?: string
  className?: string
}
```

Defaults: `placement: 'top'`.
