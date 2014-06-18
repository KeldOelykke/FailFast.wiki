[BooleanNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanNullTest.java):

	@Test(expected=FailFastException.class)
	public void testBooleanNullFailNoMessage() {
		Boolean referenceNull = null;
		try
		{
			if(checker.isBooleanNull(this, referenceNull))
			{
				failer.failBooleanNull(this, "referenceNull");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanNullFailMessage() {
		Boolean referenceNull = null;
		try
		{
			if(checker.isBooleanNull(this, referenceNull))
			{
				failer.failBooleanNull(this, "referenceNull", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testBooleanNotNullNoFail() {
		Boolean referenceNotNull = new Boolean(false);
		if(checker.isBooleanNull(this, referenceNotNull))
		{
			failer.failBooleanNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}