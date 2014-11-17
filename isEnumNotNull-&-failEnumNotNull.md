[EnumNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/enums/EnumNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testEnumNotNullFailNoMessage() {
		EFoo referenceNotNull = EFoo.VALUE_A;
		try
		{
			if(checker.isEnumNotNull(this, referenceNotNull))
			{
				failer.failEnumNotNull(this, "referenceNotNull");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}

	}
	
	@Test(expected=FailFastException.class)
	public void testEnumNotNullFailMessage() {
		EFoo referenceNotNull = EFoo.VALUE_B;
		try
		{
			if(checker.isEnumNotNull(this, referenceNotNull))
			{
				failer.failEnumNotNull(this, "referenceNotNull", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectNullNoFail() {
		EFoo referenceNull = null;
		if(checker.isEnumNotNull(this, referenceNull))
		{
			failer.failEnumNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*EnumNotNullTest.testEnumNotNullFailNoMessage: Enum 'referenceNotNull'(EFoo.VALUE_A) is NOT null.*

*EnumNotNullTest.testEnumNotNullFailMessage: Enum 'referenceNotNull'(EFoo.VALUE_B) is NOT null. Extra info goes here.*
