Welcome to the sisdai-proyecto-base wiki!

[[pagina1|Página uno]]

```python

# Create your models here.
class Batch(models.Model):
    ooid = models.PositiveIntegerField(verbose_name=_('Batch Number'), null=True, blank=True, unique=True)
    review_status = models.CharField(max_length=25, verbose_name=_('Review Status'), choices=get_approval_status_choices(), default='pending', blank=True)
    operational_status = models.CharField(max_length=25, choices=get_processing_status_choices(),  default='pending', verbose_name=_('Operational Status'), blank=True)
    is_available_for_processing = models.BooleanField(default=False, verbose_name=_('Available for Processing'))
    created_at = models.DateTimeField(auto_now_add=True, verbose_name=_('Created at'))
    organization = models.ForeignKey(Organization, on_delete=models.PROTECT, verbose_name=_('Organization'),)
    merged_into = models.ForeignKey('self', null=True, blank=True, on_delete=models.SET_NULL, related_name='merged_from', verbose_name=_('Merge into Batch'))

    def __str__(self):
        try:
            incoming = self.incomingproduct
        except IncomingProduct.DoesNotExist:
            incoming = None

        if incoming:
            sh = getattr(incoming, 'scheduleharvest', None)
            harvest_info = (
                f"{_('Schedule Harvest Number')}: {sh.ooid}"
                if sh else
                _('No Harvest')
            )
            return (
                f"{self.ooid} – {_('Incoming Product')} "
                f"id: {incoming.id} – {harvest_info}"
            )

        return f"{self.ooid} – {_('No IncomingProduct Asociated')}"

    def save(self, *args, **kwargs):
        # solo asignamos si aún no tiene ooid
        if self.ooid is None:
            with transaction.atomic():
                # bloqueamos las filas de Batch de esta organización…
                last = (
                    Batch.objects
                        .select_for_update()
                        .filter(organization=self.organization)
                        .order_by('-ooid')
                        .first()
                )
                self.ooid = (last.ooid + 1) if last else 1
        super().save(*args, **kwargs)

    @classmethod
    def validate_merge_batches(cls, batches_queryset):
        if batches_queryset.filter(merged_into__isnull=False).exists():
            raise ValidationError(
                _('You cannot merge batches that have already been merged into another batch.'),
                code='invalid_merge'
            )

        if batches_queryset.exclude(review_status='accepted').exists():
            raise ValidationError(
                _('Only batches with a Review Status of “Accepted” can be merged.'),
                code='invalid_status'
            )

        prefix = 'incomingproduct__scheduleharvest__'
        checks = {
            _('provider'): prefix + 'product_provider',
            _('product'):  prefix + 'product',
            _('variety'):  prefix + 'product_variety',
            _('phenology'): prefix + 'product_phenologies',
        }

        for label, path in checks.items():
            if batches_queryset.values_list(path, flat=True).distinct().count() != 1:
                msg = _('All batches selected must have the same %(label)s.') % {'label': label}
                raise ValidationError(msg, code='invalid_merge')

    @property
    def is_merged(self):
        return self.merged_into is not None

    @property
    def is_parent(self):
        return self.merged_from.exists()

    @property
    def children(self):
        return self.merged_from.all()

    @property
    def children_oids(self):
        return ", ".join(str(b.ooid) for b in self.children)

    @property
    def merged_into_oid(self):
        return self.merged_into.ooid if self.merged_into else ''

    def operational_status_history(self):
        return self.batchstatuschange_set.filter(field_name='operational_status')

    def review_status_history(self):
        return self.batchstatuschange_set.filter(field_name='review_status')

    def last_operational_status_change(self):
        return self.operational_status_history().order_by('-changed_at').first()

    def last_review_status_change(self):
        return self.review_status_history().order_by('-changed_at').first()

    class Meta:
        verbose_name = _('Batch')
        verbose_name_plural = _('Batches')
        constraints = [
            models.UniqueConstraint(
                    fields=['organization','ooid'],
                    name='unique_batch_ooid_per_org'
                )
            ]
```